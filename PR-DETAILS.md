## Overview

This PR introduces the royalty-splitter-registry contract, delivering a complete on-chain registry system for managing royalty distributions with percentage-based splits, proof verification, and comprehensive beneficiary tracking.

## Changes

### New Contract: royalty-splitter-registry

A robust registry system for transparent royalty management featuring:

**Registry Creation & Management**
- Create royalty split registries with multiple beneficiaries
- Enforce 100% percentage allocation across all beneficiaries
- Lock registries to prevent modifications
- Track total distributed amounts per registry
- Support up to 10 beneficiaries per registry

**Beneficiary System**
- Percentage-based allocation (basis points for precision)
- Individual beneficiary tracking per registry
- Amount received history for each beneficiary
- Automatic registry-to-beneficiary relationship mapping
- Calculate proportional shares from total amounts

**Proof Management**
- Submit cryptographic proof hashes for verification
- Authorized verifier system for proof validation
- Track proof submission history per registry
- Timestamped proof records
- Verification status tracking

**Access Control**
- Contract owner can authorize/revoke verifiers
- Registry creators can lock their registries
- Restricted update permissions for beneficiary amounts
- Role-based function access

**Query System**
- Look up registries by ID
- Find all registries by creator
- Find all registries for a beneficiary
- Retrieve beneficiary details and allocations
- Access proof data and verification status

## Technical Details

- **Lines of Code**: 317
- **Functions**: 18 (8 public, 10 read-only)
- **Data Maps**: 6 (registries, beneficiaries, creator-registries, beneficiary-registries, registry-proofs, registry-proof-counter, authorized-verifiers)
- **Maximum Beneficiaries**: 10 per registry
- **Percentage Precision**: Basis points (10000 = 100%)

## Testing

Contract passes Clarinet syntax validation with standard warnings for unchecked data (expected for registry creation and administrative functions).

## Security Considerations

- Registry locking prevents unauthorized modifications
- Percentage validation ensures accurate splits (must equal 100%)
- Creator-only access for sensitive operations
- Verifier authorization required for proof verification
- Immutable proof submission records
