# Isolated NJU sync test transfer

This is a temporary transfer of the synthetic-only Cloudflare test package. It contains no account credentials, real member data, production database IDs, routes or schedules. Existing repository content is unchanged.

Decode `nju-isolated-cloud-test-20261110.zip.base64` as Base64 into a ZIP. The decoded ZIP must be exactly 33,594 bytes with SHA-256 `7941bf53b86adafc6b4c9966dd73c4318501f4209fc94a486b7f0f78b143fc9d` before extracting. `SHA256SUMS.txt` includes the transfer-file checksum and the complete per-file archive manifest.

The archive README explains permissions, expected small test usage, synthetic smoke checks and cleanup. It does not authorize production deployment. Create and use only newly identified isolated resources, then clean up only those resources. Never reuse the production configuration or import production records.
