# Generation Vault

A Clarity smart contract for inheritance and estate planning on the Stacks blockchain. Generation Vault enables multi-generational wealth transfer through time-locked, share-based fund distribution.

## Overview

Generation Vault is a trust management system that allows a grantor to:
- Deposit STX into a secure trust vault
- Add multiple beneficiaries with custom unlock times and percentage-based shares
- Lock the trust to prevent modifications
- Enable beneficiaries to withdraw their allocated funds after their unlock block height is reached

## Features

✓ **Multi-Beneficiary Support** - Add unlimited beneficiaries with individual unlock times  
✓ **Share-Based Distribution** - Allocate funds using percentage-based shares (0-100%)  
✓ **Time-Locked Access** - Beneficiaries can only withdraw after their designated block height  
✓ **Immutable Lock** - Grantor can lock the trust to prevent post-setup modifications  
✓ **Event Logging** - Comprehensive event handlers for audit trail and transparency  
✓ **Role-Based Access Control** - Separate grantor and beneficiary permissions  

## Contract Functions

### Grantor Functions
- `add-beneficiary(beneficiary, share, unlock-height)` - Add a beneficiary before lock
- `fund-trust()` - Deposit STX into the trust vault
- `lock-trust()` - Lock the trust to prevent further modifications

### Beneficiary Functions
- `withdraw(id)` - Withdraw allocated funds after unlock block height is reached

### Read-Only Functions
- `get-trust-info()` - Query trust metadata (grantor, balance, beneficiary count, lock status)
- `get-beneficiary(id)` - Query individual beneficiary details

## Usage Example

```clarity
;; 1. Add beneficiaries (before lock)
(contract-call? .generation-vault add-beneficiary 'SP1234... u50 u100000)
(contract-call? .generation-vault add-beneficiary 'SP5678... u50 u150000)

;; 2. Fund the trust
(contract-call? .generation-vault fund-trust)

;; 3. Lock the trust (optional)
(contract-call? .generation-vault lock-trust)

;; 4. Beneficiaries withdraw after unlock block
(contract-call? .generation-vault withdraw u1)
