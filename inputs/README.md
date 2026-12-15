# R6 build input

Upload the exact owner-cleared `Skell250_R6_Owner_Candidate.zip` to this directory without unpacking it. SHA-256: `fc0effcaca274c587038b1586c459c02c435f8c0bc566cb09406793cd47cd0aa`. The branch workflow runs on that archive push; it checks the hash, recovers the pinned SDK, builds the existing project, runs portable and native host tests and uploads a test artifact. No release or merge is performed. Do not upload private recordings or credentials.
