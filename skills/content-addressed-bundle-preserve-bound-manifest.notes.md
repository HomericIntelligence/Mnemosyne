# Notes: Content-addressed bundle preserves bound manifest

## Evidence

A research campaign used a receipt chain for interface preparation. Each completion receipt recorded the SHA-256 of a preparation manifest. A later code change required a new sealed execution bundle.

The available root builder staged the whole arm root. That path also regenerated the preparation manifest. A review identified that the regenerated manifest would change the bound SHA-256 and invalidate the existing interface receipt.

The accepted action was to materialize the new bundle directly into the runner directory. The preparation manifest stayed byte-identical. The new bundle received its own content address, and the new run used that address.

## Boundary

This rule applies when the preparation record is still an accurate description of the prepared state. If the new bundle changes the prepared inputs, protocols, or model records, run a new preparation and issue a new receipt. Do not preserve an old receipt for a state it no longer describes.

## Verification Pattern

1. Read the receipt field that binds the preparation record.
2. Hash the record before the bundle operation.
3. Materialize only the bundle.
4. Hash the record again.
5. Compare both hashes and require equality.
6. Record the new bundle identity in the new run record.

## Related Decision

A content-addressed directory is immutable by identity. Add a new directory. Do not replace files under an existing address, even when the old bundle is no longer used by new runs.