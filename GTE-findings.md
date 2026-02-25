
### [S-#] ```_swapRemaining``` pulls funds from msg.sender instead of buyData.account, causing incorrect payment source and breaking buys 

https://github.com/code-423n4/2025-08-gte-perps/blob/f43e1eedb65e7e0327cfaf4d7608a37d85d2fae7/contracts/launchpad/Launchpad.sol#L538


**Description:** 

The bug lies in the graduation flow of ```Launchpad.buy()```. When a user requests more tokens than remain in bonding (e.g., supply cap reached), the system transitions to AMM graduation. This requires handling two portions of the trade:

1.Base available in bonding

->Correctly settled by pulling quote from buyData.account.

->Tokens are transferred, event emitted.

2.Remaining base tokens (beyond bonding supply)

->Handled inside _graduate → _createPairAndSwapRemaining → _swapRemaining.

->Here, the protocol creates pair and does a swap using additional quote tokens.

The issue is in _swapRemaining:

```solidity

data.quote.safeTransferFrom(
    msg.sender,      //  wrong: uses operator / gteRouter
    address(this),
    data.quoteAmount
);

```
This snippet of code wants to pull tokens from either operator/Gte-Router instead of buydata.account.

Expected: Funds should be pulled from the actual buyer (buyData.account).

Actual: Funds are pulled from msg.sender — which at this point is either the operator or the router, depending on who called buy().

Snippet Of Gterouter.sol :

```solidity

    function launchpadBuy(address launchToken, uint256 amountOutBase, address quoteToken, uint256 worstAmountInQuote)
        external
        nonReentrant
        returns (uint256 baseBought, uint256 quoteSpent)
    {
        return launchpad.buy(
            ILaunchpad.BuyData({
                account: msg.sender,
                token: launchToken,
                recipient: msg.sender,
                amountOutBase: amountOutBase,
                maxAmountInQuote: worstAmountInQuote
            })
        );
    }

```

1.Here, the router correctly sets buyData.account = msg.sender (the user).

2.However, inside Launchpad._swapRemaining, the code wrongly uses msg.sender (the router contract) when pulling quote tokens.

3.This means that instead of pulling from the buyer’s account (intended), it tries to pull from the router contract itself, which has no tokens/allowance → leading to reverts or, worse, draining router/relayer balances if pre-funded.

**Impact:** 

Because _swapRemaining pulls quote tokens from msg.sender instead of buyData.account, all Launchpad purchases revert unless the operator/router itself has funded balances and allowances.

1.Operator buys: The operator is forced to pay instead of the buyer, breaking expected accounting and making operator balances exploitable.

2.Router buys: The router contract is targeted for token pulls, which will always revert unless the router itself is pre-funded (which is never the case).

This means graduation and normal buy flows are blocked for all users, rendering the Launchpad unusable. In scenarios where the router/operator has pre-funded balances, attackers could also drain those tokens since user purchases would be subsidized by router/operator funds.

**Proof of Concept:**

Notice

This PoC shows the operator executing the transaction on behalf of the buyer.

An equivalent PoC can be written where the buyer routes through GTERouter, in which case _swapRemaining will incorrectly attempt to pull funds from the router itself — also causing a revert.

In both cases, graduation flow is broken.

1.Buyer requests a normal purchase

->Buyer (user) attempts to buy 100_000_000e18 base tokens.

->The transaction succeeds.

2.Buyer requests a larger purchase that triggers graduation

->Buyer (user) attempts to buy 800_000_000e18 base tokens.

->_checkGraduation detects that bonding supply is exhausted, so graduation is triggered.

3.Graduation process executes

->A Uniswap pair is created for the token and liquidity is added.

->Remaining portion of the user’s order is sent to _swapRemaining.

4.Issue is triggered in _swapRemaining

->_swapRemaining incorrectly calls data.quote.safeTransferFrom(msg.sender, …) instead of pulling from buyData.account.

->Since msg.sender here is the operator (or the router if called via GTERouter), the transaction reverts.

5.Result: graduation always reverts, blocking valid user purchases.

Here’s the final compiled PoC with the setup fix included:

Add in setUp():Providing role of operator to operatorAddr  for executing transactions of buyer

```solidity

operatorAddr = makeAddr("operator");

vm.mockCall(
    operatorAddr,
    abi.encodeWithSelector(
        IOperatorPanel.getOperatorRoleApprovals.selector,
        user,
        operatorAddr
    ),
    abi.encode(1)
);

```

```solidity

function test_submissionValidity() external {
    address token = _launchToken();

    // Step 1: User buys 100 million tokens successfully

    vm.startPrank(operatorAddr);
    ILaunchpad.BuyData memory buyData = ILaunchpad.BuyData({
        account: user, // Bob is buyer
        token: token,
        recipient: user,
        amountOutBase: 100_000_000e18,
        maxAmountInQuote: type(uint256).max
    });
    launchpad.buy(buyData);
    vm.stopPrank();

    // Step 2: User attempts 800 million buy to trigger graduation

    vm.startPrank(operatorAddr);
    ILaunchpad.BuyData memory buyDataa = ILaunchpad.BuyData({
        account: user, // Bob is buyer
        token: token,
        recipient: user,
        amountOutBase: 800_000_000e18, // large enough to graduate
        maxAmountInQuote: type(uint256).max
    });

    // Step 3: Graduation triggers, but swapRemaining reverts

    vm.expectRevert();
    
    launchpad.buy(buyDataa);
    
    vm.stopPrank();
}

```

**Recommended Mitigation:**  

Step 1 — Add account parameter in _createPairAndSwapRemaining

```diff
function _createPairAndSwapRemaining(
    address token,
    IUniswapV2Pair pair,
    LaunchData memory data,
    uint256 remainingBase,
    uint256 remainingQuote,
    address recipient,
+address payer // <-- new
) internal returns (uint256 additionalQuoteUsed) {
    ...
    if (remainingBase > 0 && remainingQuote > 0) {
        uint256 quoteNeeded = uniV2Router.getAmountIn({
            amountOut: remainingBase,
            reserveIn: quoteToLock,
            reserveOut: tokensToLock
        });

        if (remainingQuote >= quoteNeeded) {
            SwapRemainingData memory d = SwapRemainingData({
                token: token,
                quote: data.quote,
                recipient: recipient,
                payer: payer,   // <-- pass buyer account
                baseAmount: remainingBase,
                quoteAmount: quoteNeeded
            });

            (, uint256 quoteUsed) = _swapRemaining(d);
            return quoteUsed;
        }
    }
    return 0;
}

```

Step 2 — Update _graduate to forward buyData.account

```diff
uint256 additionalQuote = _createPairAndSwapRemaining({
    token: buyData.token,
    pair: pair,
    data: data,
    remainingBase: buyData.amountOutBase - amountOutBaseActual,
    remainingQuote: buyData.maxAmountInQuote - amountInQuote,
    recipient: buyData.recipient,
+payer: buyData.account // <-- forward buyer here
});

```

Step 3 — Update SwapRemainingData + _swapRemaining

```diff

struct SwapRemainingData {
    address token;
    address quote;
    address recipient;
+address payer;     // <-- added
    uint256 baseAmount;
    uint256 quoteAmount;
}

function _swapRemaining(
    SwapRemainingData memory data
) internal returns (uint256, uint256) {
    // Pull funds from buyer, not msg.sender
    data.quote.safeTransferFrom(
+data.payer,
        address(this),
        data.quoteAmount
    );
    ...
}

```

### [S-#] Missing Access Control on Pair Creation Enables Zero-Cost Launchpad Disruption


**Description:** 

The Launchpad protocol contains a critical vulnerability in its liquidity pair creation logic. Specifically, the 
```GTELaunchpadV2PairFactory.createPair()``` function is permissionless and allows any external caller to create a 
pair for any token combination. This behavior mirrors Uniswap V2’s design—but in the context of a coordinated 
launchpad system, it introduces a fatal flaw.

 Flow:

1.Launchpad Token Setup

A new token (e.g., DOGS) is launched via a bonding curve.

The bonding curve is active until a predefined supply (e.g., 800M DOGS) is sold.

2.Graduation Trigger

Once the bonding supply is exhausted, the Launchpad transitions to AMM-based trading.

It attempts to call createPair(DOGS, USDC) via its factory to deploy a UniswapV2-style pair.

3.Attacker Preemption

Before the Launchpad calls createPair(), a malicious user calls it first with the same token pair.

The factory deploys a valid pair contract, but with zeroed launchpadLp and launchpadFeeDistributor values.

The pair address is stored in getPair[DOGS][USDC].

4.Launchpad Failure

When the Launchpad later calls createPair(DOGS, USDC), it hits:

```solidity

if (getPair[token0][token1] != address(0)) revert("UniswapV2: PAIR_EXISTS");
The transaction reverts.

```
The fallback logic silently swallows the error, but the next line calls pair.skim(owner()) on a predicted address
that may not be deployed—leading to a runtime failure.

**Impact:** 

1.Launchpad cannot graduate tokens

2.Liquidity setup fails

3.No fees are routed

4.Attacker spends zero tokens and minimal gas

5.Protocol is blocked permanently unless patched

**Proof of Concept:**

First Update The setup to run the test:

```solidity
 function setUp() public virtual {
        quoteToken = new ERC20Harness("Quote", "QTE");
        attacker = makeAddr("attacker");
        factory = new ERC1967Factory();

        Factory = new GTELaunchpadV2PairFactory(
            address(0),
            address(0),
            address(0),
            address(0)
        );

        uniV2Router = new MockUniV2Router(address(Factory));

        bytes32 launchpadSalt = bytes32(
            abi.encode("GTE.V1.TESTNET.LAUNCHPAD", owner)
        );

        launchpad = Launchpad(
            factory.predictDeterministicAddress(launchpadSalt)
        );

        address c_logic = address(new SimpleBondingCurve(address(launchpad)));
        address v_logic = address(new LaunchpadLPVault());

        curve = SimpleBondingCurve(factory.deploy(address(c_logic), owner));
        launchpadLPVault = LaunchpadLPVault(
            factory.deploy(address(v_logic), owner)
        );

        address clobManager = makeAddr("clob manager");
        operatorAddr = makeAddr("operator");
        vm.mockCall(
            operatorAddr,
            abi.encodeWithSelector(
                IOperatorPanel.getOperatorRoleApprovals.selector,
                user,
                operatorAddr
            ),
            abi.encode(1)
        );

        distributor = address(new Distributor());
        Distributor(distributor).initialize(address(launchpad));

        address l_logic = address(
            new Launchpad(
                address(uniV2Router),
                address(0),
                clobManager,
                operatorAddr,
                distributor
            )
        );

        vm.prank(owner);
        Launchpad(
            factory.deployDeterministicAndCall({
                implementation: l_logic,
                admin: owner,
                salt: launchpadSalt,
                data: abi.encodeCall(
                    Launchpad.initialize,
                    (
                        owner,
                        address(quoteToken),
                        address(curve),
                        address(launchpadLPVault),
                        abi.encode(200_000_000 ether, 10 ether)
                    )
                )
            })
        );

        token = _launchToken();

        BONDING_SUPPLY = curve.bondingSupply(token);
        TOTAL_SUPPLY = curve.totalSupply(token);

        vm.startPrank(user);
        quoteToken.mint(user, type(uint96).max);

        quoteToken.approve(address(launchpad), type(uint256).max);
        ERC20Harness(token).approve(address(launchpad), type(uint256).max);
        vm.stopPrank();
    }
```

POC:

```solidity

function test_submissionValidity() public {
    // Step 1: Launchpad deploys a new token
    address token = _launchToken();

    // Step 2: Attacker front-runs the launchpad by creating the pair first
    // This poisons the getPair mapping with a pair that has zeroed fee routing

    vm.startPrank(attacker);
    Factory.createPair(token, address(quoteToken)); // Attacker creates DOGS-USDC pair
    vm.stopPrank();

    // Step 3: Legitimate user begins buying from the bonding curve
    vm.startPrank(user);

    // First purchase: 100M DOGS from bonding curve (valid)
    ILaunchpad.BuyData memory buyData = ILaunchpad.BuyData({
        account: user, // Bob is buyer
        token: token,
        recipient: user,
        amountOutBase: 100_000_000e18,
        maxAmountInQuote: type(uint256).max
    });
    launchpad.buy(buyData);


    // Second purchase: 800M DOGS triggers graduation to AMM
    // Launchpad tries to create DOGS-USDC pair, but fails due to PAIR_EXISTS
    // The fallback logic does not recover, and pair.skim() is called on a predicted address
    // This leads to a runtime failure or broken liquidity setup

    ILaunchpad.BuyData memory buyDataa = ILaunchpad.BuyData({
        account: user, // Bob is buyer
        token: token,
        recipient: user,
        amountOutBase: 800_000_000e18,
        maxAmountInQuote: type(uint256).max
    });

    vm.expectRevert();

    launchpad.buy(buyDataa);

    vm.stopPrank();

}
```

**Recommended Mitigation:**  

Add access control to GTELaunchpadV2PairFactory.createPair():

require(msg.sender == launchpad, "Only launchpad can create pairs");


### [S-#] Transfer Hook Restriction Blocks Reward Contributions During Bonding Phase


**Description:** 

The launch token  uses a custom ERC20 implementation with a ```_beforeTokenTransfer()``` hook that restricts transfers 
while bonding is active (unlocked == false). This hook only allows transfers to the launchpad and gteRouter.

The hook which gets triggered on every launchtoken transfer causing the issue is:

```solidity
function _beforeTokenTransfer(address from, address to, uint256 amount) internal override {
    if (!unlocked && from != launchpad && to != launchpad && to != gteRouter) {
        revert TransfersDisabledWhileBonding();
    }

    if (!unlocked) {
        if (from != launchpad && to != launchpad && to != gteRouter) revert TransfersDisabledWhileBonding();

        if (from == launchpad && to != launchpad) _increaseFeeShares(to, amount);
        else if (to != launchpad && to != gteRouter) revert TransfersDisabledWhileBonding();
    }

    if (from != launchpad) _decreaseFeeShares(from, amount);
}
```
However, the ```Distributor.addRewards()``` function in the Rewards Distributor contract is designed to allow anyone 
to contribute tokens as incentives—even during bonding. This intention is clearly stated in the function’s comment:

“Anyone can add rewards as incentive, even while a pair is still bonding.”

Despite this, the hook logic blocks transfers to the Rewards Distributor contract, making it impossible for users
to contribute rewards until bonding ends.

**Impact:** 

1.Users cannot add rewards during bonding, despite protocol intent

2.Incentive pools remain inactive during bonding phase

3.Community participation and early liquidity incentives are blocked

4.Contradiction between token logic and reward system design

**Proof of Concept:**

```solidity

function test_addrewards() public {
    // Step 1: Launch a new token via the Launchpad
    address token = _launchToken();

    // Step 2: Simulate user interaction
    vm.startPrank(user);

    // Step 3: User buys 1000 DOGS tokens from the bonding curve
    // This is a valid purchase during bonding phase
    ILaunchpad.BuyData memory buyData = ILaunchpad.BuyData({
        account: user, // Bob is buyer
        token: token,
        recipient: user,
        amountOutBase: 1000e18,
        maxAmountInQuote: type(uint256).max
    });
    launchpad.buy(buyData);

    // Step 4: User attempts to add DOGS and quote tokens as rewards
    // This should be allowed per protocol design, even during bonding
    // However, the transfer hook in DOGS token blocks this transfer
    // because the recipient (Distributor contract) is not whitelisted
    // Result: Transfer reverts with TransfersDisabledWhileBonding()

    vm.expectRevert();

    IDistributor(distributor).addRewards(
        token,
        address(quoteToken),
        1000e18,
        1000e18
    );

    vm.stopPrank();
}
```

**Recommended Mitigation:**  

Allow transfers of Launchtokens as rewards to distributor contract as well:

```diff

+address public distributor;

function _beforeTokenTransfer(address from, address to, uint256 amount) internal override {
+if (!unlocked && from != launchpad && to != launchpad && to != gteRouter && to != distributor) {
        revert TransfersDisabledWhileBonding();
    }

    if (!unlocked) {
        if (from != launchpad && to != launchpad && to != gteRouter && to != distributor) revert TransfersDisabledWhileBonding();

        if (from == launchpad && to != launchpad) _increaseFeeShares(to, amount);
        else if (to != launchpad && to != gteRouter && to != distributor) revert TransfersDisabledWhileBonding();
    }

    if (from != launchpad) _decreaseFeeShares(from, amount);
}

```

### [S-#] Incorrect Reward Recipient in Distributor::increaseStake() and decreaseStake() — Rewards Sent to Launchpad Instead of User

**Description:** 

When a user stakes or unstakes tokens via the Launchpad, pending rewards are calculated and distributed. 
However, due to incorrect recipient logic in the Distributor contract, these rewards are sent to the Launchpad contract 
(msg.sender) instead of the actual user (account). This results in permanent loss of rewards unless manually 
claimed beforehand—an undocumented and critical flaw.

There is no mechanism to recover the rewards once they are transferred into the Launchpad contract—they 
are effectively locked forever.

Technical Description

1. Initial Stake

User purchases tokens via Launchpad.

Launchpad calls Distributor::increaseStake(account, amount).

No rewards are distributed yet.

2. Rewards Added

Protocol calls Distributor::addRewards() with a known amount (e.g., 1000 tokens).

TotalPendingRewardsIncreased is emitted correctly.

3. Second Stake

User purchases again.

Launchpad calls Distributor::increaseStake(account, amount) a second time.

Rewards racker calculates pending rewards and returns pending rewards amount to distributor. 
And distributor calls _distributeAssets().

4. Bug Triggered in Stake

_distributeAssets() sends rewards to msg.sender (Launchpad), not account (user).

Transfer event shows reward tokens sent to Launchpad.

User receives only the new stake—not the pending rewards.


Supporting Snippets

1.increaseStake() — Only Callable by Launchpad

```solidity
function increaseStake(address launchAsset, address account, uint96 shares)
    external
    onlyLaunchpad
{
    RewardPoolData storage rs = RewardsTrackerStorage.getRewardPool(launchAsset);

    (uint256 baseAmount, uint256 quoteAmount) = rs.stake(account, shares);
    _distributeAssets(launchAsset, baseAmount, rs.quoteAsset, quoteAmount);
}
```

distributeassets-transfer tokens to msg.sender

```solidity

   function _distributeAssets(address base, uint256 baseAmount, address quote, uint256 quoteAmount) internal {
        if (baseAmount > 0) {
            _decreaseTotalPending(base, baseAmount);
            base.safeTransfer(msg.sender, baseAmount);
        }

        if (quoteAmount > 0) {
            _decreaseTotalPending(quote, quoteAmount);
            quote.safeTransfer(msg.sender, quoteAmount);
        }
    }

```

2.decreaseStake() — Same Bug

```solidity
function decreaseStake(address launchAsset, address account, uint96 shares)
    external
    onlyLaunchpad
    returns (uint256 baseAmount, uint256 quoteAmount)
{
    RewardPoolData storage rs = RewardsTrackerStorage.getRewardPool(launchAsset);

    (baseAmount, quoteAmount) = rs.unstake(account, uint96(shares));
    _distributeAssets(launchAsset, baseAmount, rs.quoteAsset, quoteAmount);
}
```

Both functions are restricted to onlyLaunchpad.

Therefore, msg.sender inside _distributeAssets() is always the Launchpad.

Rewards are misrouted to Launchpad instead of account(user).

**Impact:** 

1.Users lose pending rewards unless they manually call claim() before staking or unstaking.

2.Rewards are locked in Launchpad contract with no recovery path.

3.There is no way to retrieve the rewards once they are transferred into the Launchpad contract.

4.Behavior is undocumented and violates user expectations.

**Proof of Concept:**

```solidity

/// @notice PoC for misrouted rewards during Distributor::increaseStake() flow.
/// This test demonstrates how pending rewards are incorrectly sent to Launchpad instead of the user.
/// NOTE: This PoC focuses only on increaseStake(). A similar test can be created for decreaseStake().


function test_submissionValidity() public {
    // Deploy a new launch token for testing
    address token = _launchToken();

    vm.startPrank(user);

    // Step 1: User buys 1000 launch tokens via Launchpad
    // This triggers Distributor::increaseStake(user, 1000e18)
    // No rewards are distributed yet at this point

    ILaunchpad.BuyData memory buyData = ILaunchpad.BuyData({
        account: user,        
        token: token,          
        recipient: user,       
        amountOutBase: 1000e18,
        maxAmountInQuote: type(uint256).max
    });

    launchpad.buy(buyData);

    // Step 2: Add rewards to Distributor
    // For simplicity, only quote asset rewards are added here.
    // In real scenarios, rewards can be added for both base and quote assets.
    // This setup is just to demonstrate the pending reward logic.

    quoteToken.approve(address(distributor), type(uint256).max);
    IDistributor(distributor).addRewards(
        token,
        address(quoteToken),
        0,            // No base asset rewards added in this test
        1000e18       // Quote asset rewards added
    );

    // Step 3: User buys 10 more launch tokens
    // This triggers Distributor::increaseStake(user, 10e18)
    // Before updating stake, pending rewards are calculated and distributed.
    // Due to the bug, rewards are sent to msg.sender (Launchpad) instead of user.

    ILaunchpad.BuyData memory buyDataa = ILaunchpad.BuyData({
        account: user,
        token: token,
        recipient: user,
        amountOutBase: 10e18,
        maxAmountInQuote: type(uint256).max
    });

    launchpad.buy(buyDataa);

 
    vm.stopPrank();
}

```
Trace Evidence: Misrouted Reward Transfer During increaseStake()

This trace shows the flow of a user's second stake via Launchpad, where pending rewards are calculated and distributed. However, due to incorrect recipient logic, the rewards are sent to the Launchpad contract (msg.sender) instead of the user (account).

├─ [53384] Launchpad::increaseStake(user: [0x6CA6d1e2D5347Bfab1d91e883F1915560e09129D], 10e18) [delegatecall]
│   ├─ [52207] Distributor::increaseStake(LaunchToken: [0x4f49438639052E58CA9B25f3a09e1016ef868E98], user: [0x6CA6d1e2D5347Bfab1d91e883F1915560e09129D], 10e18)
│   │   ├─ emit TotalPendingRewardsDecreased(asset: ERC20Harness: [0x5615dEB798BB3E4dFa0139dFa1b3D433Cc23b72f], amount: 1000e18)
│   │   ├─ ERC20Harness::transfer(to: [0xDc785bf5611c8A6e164EC81771f4d9e60e1426f5], value: 1000e18)
│   │   │   ├─ emit Transfer(from: Distributor: [0x1d1499e622D69689cdf9004d05Ec547d650Ff211], to: Launchpad: [0xDc785bf5611c8A6e164EC81771f4d9e60e1426f5], value: 1000e18)
│   │   │   └─ ← [Return] true
│   │   └─ ← [Return] 0, 1000e18
└─ ← [Stop]

**Recommended Mitigation:**  

Update _distributeAssets() to accept account as a parameter and use it as the recipient and then transfer tokens:

```

_distributeAssets(launchAsset, baseAmount, rs.quoteAsset, quoteAmount, account);

```

### [S-#] Unreachable _endRewards() Condition Creates Lifecycle Deadlock in Launchpad 

**Description:** 

The GTE Launchpad bonding curve system includes a lifecycle hook intended to shut down the rewards pool 
once all fee shares are depleted during the bonding phase. However, the condition that triggers this shutdown 
is logically unreachable, resulting in a permanent phantom rewards state.

Located in LaunchToken.sol, inside _decreaseFeeShares(...):

```solidity

if (totalFeeShare == 0 && !unlocked) _endRewards();

```
This line is intended to trigger the reward shutdown when:

All fee shares are depleted (totalFeeShare == 0)

Bonding is still active (!unlocked)

Why This Condition Is Unreachable

Fee shares can only be reduced via _decreaseFeeShares(...), which is triggered by token transfers.

During bonding (unlocked == false), transfers are restricted by _beforeTokenTransfer(...):

```solidity
if (!unlocked && from != launchpad && to != launchpad && to != gteRouter) {
    revert TransfersDisabledWhileBonding();
}
```
This prevents users from transferring tokens freely, which is required to reduce bondingShare[account] and ultimately totalFeeShare.

Once bonding completes (unlocked == true), transfers are allowed, and users can reduce their fee shares. However, the condition !unlocked now fails, so _endRewards() is never triggered.

To reach totalFeeShare == 0, users must transfer tokens

To transfer tokens freely, bonding must be inactive (unlocked == true)

But the condition requires bonding to be active (!unlocked) to trigger _endRewards()

So the system is asking for bonding to stay active, while also needing it to be inactive for users to 
unstake and reduce totalFeeShare.

That’s a logical deadlock.

Impact Flow:

1.totalFeeShare never reaches zero during bonding due to transfer restrictions

2.After bonding ends, even if totalFeeShare == 0, the condition fails due to !unlocked == false

3._endRewards() is never called

4.ILaunchpad.endRewards() never executes

5.distributor.endRewards(pair) is skipped

6.pair.endRewardsAccrual() is never triggered

7.rewardsPoolActive remains true

8._update(...) never runs

9.RewardsPoolDeactivated is never emitted


**Impact:** 

1. Rewards Pool Never Deactivates

pair.endRewardsAccrual() is never called

rewardsPoolActive remains true indefinitely

Phantom rewards appear to be accruing even after bonding ends

2. Reserve Sync Never Occurs

_update(...) inside endRewardsAccrual() is never triggered

LP reserves (reserve0, reserve1) remain stale

**Proof of Concept:**

First Update The setup to run the POC:

```solidity

// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

// Required imports for launchpad, bonding curve, distributor, mocks, and harnesses
import {Distributor} from "contracts/launchpad/Distributor.sol";
import {Launchpad} from "contracts/launchpad/Launchpad.sol";
import {ILaunchpad} from "contracts/launchpad/interfaces/ILaunchpad.sol";
import {SimpleBondingCurve} from "contracts/launchpad/BondingCurves/SimpleBondingCurve.sol";
import {IBondingCurveMinimal} from "contracts/launchpad/BondingCurves/IBondingCurveMinimal.sol";
import {LaunchToken} from "contracts/launchpad/LaunchToken.sol";
import {LaunchpadLPVault} from "contracts/launchpad/LaunchpadLPVault.sol";
import {IDistributor} from "contracts/launchpad/interfaces/IDistributor.sol";

import {ERC1967Factory} from "@solady/utils/ERC1967Factory.sol";
import {ERC20Harness} from "../harnesses/ERC20Harness.sol";
import {MockUniV2Router} from "../mocks/MockUniV2Router.sol";
import {FixedPointMathLib} from "@solady/utils/FixedPointMathLib.sol";

import {ICLOBManager} from "contracts/clob/ICLOBManager.sol";
import {IOperatorPanel} from "contracts/utils/interfaces/IOperatorPanel.sol";
import {OperatorPanel} from "../../contracts/utils/OperatorPanel.sol";
import {GTERouter} from "../../contracts/router/GTERouter.sol";
import {GTELaunchpadV2PairFactory} from "../../contracts/launchpad/uniswap/GTELaunchpadV2PairFactory.sol";

import {Vm} from "forge-std/Vm.sol";
import "forge-std/Test.sol";

// Launchpad test setup required to run the PoC
contract LaunchpadTestBase is Test {
    using FixedPointMathLib for uint256;

    address attacker;
    ERC1967Factory factory;
    Launchpad launchpad;
    address distributor;
    IBondingCurveMinimal curve;
    LaunchpadLPVault launchpadLPVault;
    GTELaunchpadV2PairFactory Factory;
    ERC20Harness quoteToken;
    MockUniV2Router uniV2Router;

    address owner = makeAddr("owner");
    address user = makeAddr("user");
    address dev = makeAddr("dev");
    address operatorAddr;

    uint256 constant MIN_BASE_AMOUNT = 100_000_000;
    address token;
    uint256 BONDING_SUPPLY;
    uint256 TOTAL_SUPPLY;

    function setUp() public virtual {
        quoteToken = new ERC20Harness("Quote", "QTE");
        attacker = makeAddr("attacker");
        factory = new ERC1967Factory();

        Factory = new GTELaunchpadV2PairFactory(address(0), address(0), address(0), address(0));
        uniV2Router = new MockUniV2Router(address(Factory));

        bytes32 launchpadSalt = bytes32(abi.encode("GTE.V1.TESTNET.LAUNCHPAD", owner));
        launchpad = Launchpad(factory.predictDeterministicAddress(launchpadSalt));

        address c_logic = address(new SimpleBondingCurve(address(launchpad)));
        address v_logic = address(new LaunchpadLPVault());

        curve = SimpleBondingCurve(factory.deploy(address(c_logic), owner));
        launchpadLPVault = LaunchpadLPVault(factory.deploy(address(v_logic), owner));

        address clobManager = makeAddr("clob manager");
        operatorAddr = makeAddr("operator");

        vm.mockCall(
            operatorAddr,
            abi.encodeWithSelector(IOperatorPanel.getOperatorRoleApprovals.selector, user, operatorAddr),
            abi.encode(1)
        );

        distributor = address(new Distributor());
        Distributor(distributor).initialize(address(launchpad));

        address l_logic = address(new Launchpad(
            address(uniV2Router),
            address(0),
            clobManager,
            operatorAddr,
            distributor
        ));

        vm.prank(owner);
        Launchpad(factory.deployDeterministicAndCall({
            implementation: l_logic,
            admin: owner,
            salt: launchpadSalt,
            data: abi.encodeCall(
                Launchpad.initialize,
                (
                    owner,
                    address(quoteToken),
                    address(curve),
                    address(launchpadLPVault),
                    abi.encode(200_000_000 ether, 10 ether)
                )
            )
        }));

        token = _launchToken();
        BONDING_SUPPLY = curve.bondingSupply(token);
        TOTAL_SUPPLY = curve.totalSupply(token);

        vm.startPrank(user);
        quoteToken.mint(user, type(uint96).max);
        quoteToken.approve(address(launchpad), type(uint256).max);
        ERC20Harness(token).approve(address(launchpad), type(uint256).max);
        vm.stopPrank();
    }

    function _launchToken() internal returns (address) {
        uint256 fee = launchpad.launchFee();
        deal(dev, 30 ether);

        vm.prank(dev);
        return launchpad.launch{value: fee}("TestToken", "TST", "https://testtoken.com");
    }
}

```


```solidity

function test_submissionValidity() public {

    address token = _launchToken();

    vm.startPrank(user);

    // Step 3: First purchase of 500M tokens via bonding curve
    // This initiates bonding and mints tokens to the user

    ILaunchpad.BuyData memory buyData = ILaunchpad.BuyData({
        account: user,
        token: token,
        recipient: user,
        amountOutBase: 500_000_000e18,
        maxAmountInQuote: type(uint256).max
    });
    launchpad.buy(buyData);

    // Step 4: Second purchase of 300M tokens
    // This pushes total sold to 800M, triggering bonding graduation

    ILaunchpad.BuyData memory buyDataa = ILaunchpad.BuyData({
        account: user,
        token: token,
        recipient: user,
        amountOutBase: 300_000_000e18,
        maxAmountInQuote: type(uint256).max
    });
    launchpad.buy(buyDataa);

    // Step 5: Transfer all 800M tokens to another address
    // This triggers _decreaseFeeShares() via _beforeTokenTransfer
    // Goal: reduce totalFeeShare to zero
    IERC20(buyData.token).safeTransfer(address(quoteToken), 800_000_000e18);

    vm.stopPrank();

        //Trace Validation (from logs):
    // - FeeShareDecreased emitted for full 800M
    // - console.log shows: totalFeeShare == 0, unlocked == true
    // - "inside condition" log never prints
    // - _endRewards() never called
    // - RewardsPoolDeactivated never emitted
    // - LP pair remains in phantom reward state

    // The condition:
    //   if (totalFeeShare == 0 && !unlocked) _endRewards();
    // is unreachable because:
    //   - Transfers are restricted during bonding (so fee shares can't decay)
    //   - After bonding ends (unlocked == true), the condition fails
}

```

**Recommended Mitigation:**  


```diff
+if (totalFeeShare == 0 && unlocked) {
    _endRewards();
}

```

### [S-#] addRewards() Fails to Validate Quote Asset Consistency, Leading to Silent Misrouting in Newly Launched Tokens

**Description:** 

The ```addRewards()``` function in the GTE Launchpad system fails to validate that the quote asset provided by the caller matches the quote asset actually paired with the launch token. This creates a silent misrouting risk, especially for newly launched tokens, where users may assume the quote asset is still USDC (or any previously used asset), while the owner may have updated the global currentQuoteAsset to something else (e.g., USDT).

This flaw does not rely on malicious behavior. ```Even with a trusted owner, the lack of validation causes real composability risk``` users injecting rewards into what they believe is the correct pool may inadvertently target the wrong quote asset, leading to wasted funds, broken reward logic, and silent dilution.

**Impact:** 

1.Silent reward misrouting: rewards may be added to the wrong pool or discarded

2.User confusion: especially for new launches, users won’t know the quote asset changed

3.Protocol fragility: assumptions about quote asset consistency are not enforced

4.No malicious actor needed: this is a design flaw, not a trust issue

5.Economic loss: users may inject large rewards that never reach intended recipients

**Proof of Concept:**

```solidity
function test_submissionValidity() public {
    // Step 1: Launch token DOGS with default quote asset (likely USDC)
    // This simulates an earlier token launch with a known quote pairing

    address tokendogs = _launchTokendogs();

    address usdt = 0xdAC17F958D2ee523a2206206994597C13D831ec7;

    // Step 3: Owner updates the global quote asset to USDT
    // This affects all future launches, but users may not be aware of the change

    vm.startPrank(owner);
    LaunchToken(usdt).approve(address(launchpad), 1); 
    launchpad.updateQuoteAsset(usdt); // Now, new tokens will be paired with USDT
    vm.stopPrank();

    // Step 4: Launch a new token (CATS), which is now paired with USDT
    // This simulates a fresh launch after the quote asset update

    address tokencats = _launchTokencats();

    // Step 5: User prepares to inject rewards
    // Assumes quoteToken is USDC (or any token mismatched with USDT)
    vm.startPrank(user);
    quoteToken.approve(address(distributor), type(uint256).max); // Approve distributor to pull quoteToken

    // Step 6: User calls addRewards with USDT as quote asset
    // BUG: `token` is undefined here — should be `tokencats`
    // Also, this call assumes USDT is correct — but if user had used USDC, it would silently misroute

    IDistributor(distributor).addRewards(token, usdt, 0, 500_000e18); 
}

```
**Recommended Mitigation:**  
Add in addRewards():

// Validate that the provided quote asset matches the one stored in the reward pool

```solidity
if (rs.quoteAsset != quoteAsset) {
    revert QuoteAssetMismatch(rs.quoteAsset, quoteAsset);
}
```