# ObjectVeil 7.2.0

ObjectVeil 7.2.0 lets you publish a migration to cloud storage before starting cold verification. The cache and migration tool also share improvements to parallel uploads and restores on Azure Blob Storage, Amazon S3 and Google Cloud Storage.

## Migration

The default migration still uploads and verifies each captured generation. If downloads are slowing a large import, run `objectveil-migrate` with `--upload-only`. The tool can start private captures during destination checks and reuse a transfer slot while the previous file finishes catalog publication.

**A successful upload-only pass leaves verification pending.** Keep the source and job directory. Wait for the uploader to exit, then replace `--upload-only` with `--verify-only` on the same job. Check the report, resolve skipped files and complete the verified handoff before cutover. [Migration procedure](https://github.com/rcjackson0926/objectveil/blob/v7.2.0/docs/migration.md#separate-upload-and-verification-passes)

## Cloud transfers

- The optional `primary.max_upload_requests` setting limits simultaneous data PUTs and multipart parts across files on one cloud client. The default is 8. Restart the daemon after changing it.
- Concurrent restores share extra streams and use smaller ranges under load. Slow reads can resume from the first missing byte when the original strong ETag is available. Extra requests can increase cloud GET charges.
- Migration reads independent catalog partitions concurrently and checkpoints them in order. Completed downloads can release staging space as soon as cleanup is confirmed.
- The restore profile separates time waiting for response data from time spent finalizing files locally. [Performance tuning](https://github.com/rcjackson0926/objectveil/blob/v7.2.0/docs/TUNING.md)

## Upgrade from 7.1.0

Keep the existing namespace, configuration, catalog and archives. No conversion or re-upload is required. Preserve the original keystore for encrypted deployments. Fence writers, install the complete matching release and restart every managed Perforce process with its new preload library. [Upgrade guide](https://github.com/rcjackson0926/objectveil/blob/v7.2.0/docs/upgrading.md)

For a new plaintext deployment, one `primary` cloud location holds standalone files, small-file packs, recovery metadata and the catalog. Generate one namespace UUID and share it across the cache and migration configurations. [Azure example](https://github.com/rcjackson0926/objectveil/blob/v7.2.0/docs/examples/objectveil.azure.example.jsonc) · [Configuration guide](https://github.com/rcjackson0926/objectveil/blob/v7.2.0/docs/CONFIGURATION.md)

## Linux x86-64 downloads

Run `getconf GNU_LIBC_VERSION` on the target host and verify the selected asset against the attached `SHA256SUMS`.

| Host | Recommended download |
| --- | --- |
| glibc 2.17 through 2.38 | `objectveil-7.2.0-linux-x86_64-glibc2.17.tar.gz` |
| glibc 2.39 or newer | `objectveil-7.2.0-linux-x86_64-glibc2.39.tar.gz` |
| Debian or Ubuntu with glibc 2.39 or newer | `objectveil_7.2.0_amd64.deb` |
| RHEL 9 with glibc 2.34 | `objectveil-7.2.0-1.el9.x86_64.rpm` |

Each tarball includes eight executables, the matching preload library and operator documentation. Follow the [installation instructions](https://github.com/rcjackson0926/objectveil/blob/v7.2.0/INSTALL.txt).
