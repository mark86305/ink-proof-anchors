# Ink Proof anchors

A public, append-only list of SHA-256 fingerprints of files held in a private
authorship vault. Each batch is a new file under `anchors/YYYY/MM/DD/`.

Each line is: `sha256 size_bytes received_at_utc vault_id`

A fingerprint reveals nothing about a file's contents. It lets anyone holding
the original file confirm, from this repository's public history, that the
file existed in exactly that form when the batch was committed.

To check a file on Windows: `certutil -hashfile "FILE" SHA256`, then search
this repository for the result.
