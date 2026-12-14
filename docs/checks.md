# Checks

## No acquisition hash recorded

Key `acquisition_hash_recorded`, severity critical, weight 20. Without a hash at acquisition, later integrity cannot be proven. Fix: Record SHA-256 at acquisition and verify before every analysis.

## Write blocker not used

Key `write_blocker_used`, severity critical, weight 18. Mounting original media read-write alters timestamps and data. Fix: Image through a validated hardware or software write blocker.

## Chain of custody is incomplete

Key `chain_of_custody_complete`, severity high, weight 16. Gaps in custody undermine admissibility and trust. Fix: Log every transfer with person, time, purpose and seal state.

## Verification hash does not match

Key `verification_hash_matches`, severity high, weight 14. A mismatched hash means the image changed or was corrupted. Fix: Quarantine the image, re-image from original media, document why.

## Imaging log not saved

Key `imaging_log_saved`, severity medium, weight 10. Tool, settings and bad-sector handling must be reproducible. Fix: Save the full imaging log with the case file.

## Original media not sealed and stored

Key `original_sealed_stored`, severity medium, weight 10. Unsealed originals invite tampering claims. Fix: Seal, label and store originals in access-controlled storage.

## Timezone basis not documented

Key `timezone_documented`, severity medium, weight 6. Timeline errors of hours come from undocumented time bases. Fix: Record device timezone, UTC offset and clock-skew measurement.

## Analyst notes not signed

Key `analyst_notes_signed`, severity low, weight 6. Unsigned notes weaken the examination record. Fix: Sign and date contemporaneous analyst notes.
