# Bronika releases

Signed release files for a private, household Android software suite. This repository holds only release files; there is no source code here, and the
software is not offered for public use or support.

Each release carries the sixteen application packages, `catalogue.json` (the list of current versions, sizes and SHA-256 checksums) and
`catalogue.json.sig` (the catalogue's signature). Every package is signed with the Bronika release key, certificate SHA-256
`d36df2655c6fd63acc9c46406b7f901381e5989df55ad8d00a65c11ab9aafb30`. The Bronika Account application verifies the signature, the checksums and the signing
certificate before it installs anything.
