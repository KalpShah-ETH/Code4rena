### [S-#] Governance Parameter Setters Validate Against Current Drawing State Instead of Target Drawing, Blocking Parameter Updates


**Description:** 

The ```setGovernancePoolCap()``` function in the Jackpot contract contains a critical validation logic flaw where it validates parameter changes against the current drawing's LP state, but the parameters only take effect in the next drawing to be initialized. 

When the owner calls ```setGovernancePoolCap()``` during an active drawing, invokes ```jackpotLPManager.setLPPoolCap(currentDrawingId, _calculateLpPoolCap(normalBallMax))```, passing the current drawing ID for validation.

The validation in JackpotLPManager.setLPPoolCap() checks if the new pool cap is less than the current drawing's lpPoolTotal + pendingDeposits, reverting with ```InvalidLPPoolCap()``` if the condition fails.

However, this parameter change only affects the next drawing when ```_setNewDrawingState()``` copies global parameters into the new drawing's frozen state.

This creates a validation mismatch where:

1.The validation checks Drawing 1's LP state (e.g., 13M USDC total)

2.But the parameter change only affects Drawing 2 (which will have different LP state after Drawing 1 settles)

3.The owner cannot reduce parameters for Drawing 2 when Drawing 1 has high LP values"


Affected Functions:

The same validation flaw exists in all governance parameter setter functions:

-setNormalBallMax() - line 888 calls setLPPoolCap(currentDrawingId, ...)
-setLpEdgeTarget() - line 1017 calls setLPPoolCap(currentDrawingId, ...) 
-setReserveRatio() - line 1047 calls setLPPoolCap(currentDrawingId, ...) 
-setTicketPrice() - line 1130 calls setLPPoolCap(currentDrawingId, ...) 

All these functions validate against currentDrawingId's state but only affect future drawings initialized by _setNewDrawingState().


**Impact:** 

1.Loss of Governance Control: The owner cannot reduce risk exposure (pool caps) or adjust economic parameters when needed, even though the changes are intended for future drawings that will have different LP states

2.Operational Blocking: If Drawing 1 has 13M USDC in LP deposits, the owner cannot set a 5M cap for Drawing 2, even though Drawing 2 may have significantly lower LP values after settlement and withdrawals

3.Economic Risk Management Failure: The protocol cannot respond to changing market conditions or risk requirements because parameter updates are blocked by unrelated current drawing state


**Proof of Concept:**
```javascript
  describe("PoC", async () => {  

it("demonstrates the C4 submission's validity", async () => {  
  // Get drawing duration from deployment params  
  const drawingDurationInSeconds = BigInt(jackpotSystem.deploymentParams.drawingDurationInSeconds);  
    
  // Step 0: Increase governance pool cap to allow large deposits  
  const largePoolCap = usdc(100_000_000); // 100M USDC  
  await jackpot.connect(owner.wallet).setGovernancePoolCap(largePoolCap);  
    
  // Mint USDC for test accounts  
  await usdcMock.mint(buyerOne.address, usdc(20_000_000));  
  await usdcMock.mint(buyerTwo.address, usdc(5_000_000));  
    
  // Step 1: Setup Drawing 1 with high LP deposits  
  
  const initialLPDeposit = usdc(10_000_000); // 10M USDC  
  await usdcMock.connect(buyerOne.wallet).approve(await jackpot.getAddress(), initialLPDeposit);  
  await jackpot.connect(buyerOne.wallet).lpDeposit(initialLPDeposit);  
    
  // Add more deposits to create pending deposits  

  const additionalDeposit = usdc(2_000_000); // 2M USDC  
  await usdcMock.connect(buyerTwo.wallet).approve(await jackpot.getAddress(), additionalDeposit);  
  await jackpot.connect(buyerTwo.wallet).lpDeposit(additionalDeposit);  
    
  // New cap owner wants to set (5M - less than current total)  

  const newGovernancePoolCap = usdc(5_000_000);  
    
  console.log("=== Initial State ===");  
  console.log("Drawing ID:", await jackpot.currentDrawingId());  
  const lpState = await jackpotLPManager.getLPDrawingState(await jackpot.currentDrawingId());  
  console.log("LP Pool Total:", lpState.lpPoolTotal);  
  console.log("Pending Deposits:", lpState.pendingDeposits);  
  console.log("Total LP:", lpState.lpPoolTotal + lpState.pendingDeposits);  
  console.log("Current Governance Cap:", await jackpot.governancePoolCap());  
    
  // THE CORE ISSUE: Owner tries to reduce cap for FUTURE drawing (Drawing 2)  
  // But validation checks CURRENT drawing (Drawing 1) state  

  console.log("\n=== Demonstrating Validation Logic Bug ===");  
  console.log("Owner wants to set cap for Drawing 2 (next drawing)");  
  console.log("But setGovernancePoolCap() validates against Drawing 1 (current drawing)");  
  console.log("Attempting to set cap to:", newGovernancePoolCap);  
    
  // This REVERTS because validation checks: 5M < (1M + 12M) = 13M  
  // Even though the parameter would only affect Drawing 2, not Drawing 1
    
  await expect(  
    jackpot.connect(owner.wallet).setGovernancePoolCap(newGovernancePoolCap)  
  ).to.be.revertedWithCustomError(jackpotLPManager, "InvalidLPPoolCap");  
    
  console.log("Transaction REVERTED");  
  console.log("\n=== Why This Is Wrong ===");  
  console.log("1. setGovernancePoolCap() calls setLPPoolCap(currentDrawingId, ...) at line 951");  
  console.log("2. setLPPoolCap() validates: newCap >= currentLP.lpPoolTotal + pendingDeposits");  
  console.log("3. This checks Drawing 1's state (13M USDC)");  
  console.log("4. But the parameter only affects Drawing 2 (initialized later via _setNewDrawingState)");  
  console.log("5. Drawing 2 will have DIFFERENT LP state after Drawing 1 settles");  
  console.log("\n=== Result ===");  
  console.log("Owner CANNOT reduce cap for Drawing 2 because Drawing 1 has high LP deposits");  
  console.log("This is a validation mismatch - checking wrong drawing's state");  
});


});

```
**Recommended Mitigation:**  

Remove setlppoolcap call in setGovernancePoolCap():
```diff
function setGovernancePoolCap(uint256 _governancePoolCap) external onlyOwner {  
    if (_governancePoolCap == 0) revert JackpotErrors.InvalidGovernancePoolCap();  
      
    uint256 oldGovernancePoolCap = governancePoolCap;  
    governancePoolCap = _governancePoolCap;  

-Remove this line: jackpotLPManager.setLPPoolCap(currentDrawingId, _calculateLpPoolCap(normalBallMax));  
      
    emit GovernancePoolCapUpdated(currentDrawingId, oldGovernancePoolCap, _governancePoolCap);  
}
```