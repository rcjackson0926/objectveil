# ObjectVeil release changes

## 7.2.0

This release improves cloud transfer scheduling for the cache and migration
tool. Existing 7.1.0 archives and catalogs require no conversion or re-upload.

- Add `objectveil-migrate --upload-only` to defer cold verification until
  publication finishes. Retain the source and job state, then run
  `--verify-only` on the same job before cutover. The default still verifies
  captured file generations.
- Begin private captures during destination checks. Start new transfers as
  earlier payloads finish while their catalog entries are still publishing.
  Keep staging reservations until the corresponding cleanup is confirmed.
- Share upload capacity between data PUTs and multipart parts. Configure
  `primary.max_upload_requests` on cloud backends to adjust the per-client
  limit. It defaults to 8.
- Distribute available range requests across concurrent restores. Resume
  slow reads under the original strong ETag and verify assembled data.
  Report request, transfer and finalization timings in the restore profile.
- Read independent catalog partitions concurrently with ordered checkpoints
  and keep download workers supplied across inventory pages. Preserve local
  deletion history when restoring plaintext archives.
- Update `serde_json` and the `curve25519-dalek` dependency used by
  `ed25519-dalek`.

## 7.1.0

Includes RCS archive fixes, bounded read retries and queued validation under
bulk-read load, alongside single-location storage and migration improvements.
No stored-data conversion or archive re-upload is required.

- Queue read-only validation behind 16 workers with up to 64 admitted ENSURE
  operations. Report capacity pressure separately from backend failures and
  retain capacity until cancelled blocking validation actually finishes.
- Reserve socket queue capacity before accepting connections, allowing bounded
  bursts to wait in the kernel backlog instead of resetting accepted requests.
- Retry temporary transport and backend-unavailable read errors twice within
  one operation deadline. Admission pressure and restore/open eviction races
  wait within that same deadline; protocol and integrity failures remain terminal.

- Update the URL dependency to 2.5.9 to address the upstream
  [RUSTSEC-2026-0592](https://rustsec.org/advisories/RUSTSEC-2026-0592)
  denial of service. Refresh the separate fuzz dependency graph as well.

- Restore cold archives through symlinked depot paths even when intermediate
  local directories are absent. This fixes false missing-file errors for
  Perforce RCS `,v` archives and other managed archive layouts.
- Ask the daemon again on each managed read miss. A previous NOTFOUND result
  can no longer hide an archive published by another process during the
  absence-record retention interval. Temporary write probes remain local.
- Preserve directory-only path semantics for reads and deletes, while keeping
  directory imports and read-only exports inside the writer safety boundary.
- Support release-candidate Debian and RHEL 9 package versions with correct
  ordering below the corresponding stable version.

## 7.1.0-rc.1

- A new cloud deployment can store Perforce version files, packed objects, recovery metadata and the partitioned catalog together in one `primary` Azure container, S3 bucket or GCS bucket. Existing encrypted deployments continue using their original keystore.
- Small-file packs can seal concurrently. A rewrite supersedes the older generation in an open pack. Independent archive paths and catalog partitions can publish concurrently, and cache writers can compact a busy partition in the background.
- The optional `upload_publication_overlap` setting enables more concurrent work when a cache drains an existing disk backlog. It defaults to `false` for live Perforce submits.
- Migration can capture and copy files while discovery continues, spill large directory listings to disk and restore multiple members from a single downloaded pack. Catalog and content verification still guard publication and recovery.
- Linux x86-64 tarballs are available for glibc 2.17 and glibc 2.39.

## 7.0.1

A maintenance release in the same native format generation as 7.0.0. It changes
no configuration, catalog, key or manifest format and needs no conversion.

- Preserve shared-content GC wakeups when an obliterate or ingest completes
  during a pass, and track catalog publications through completion so a
  publication already underway cannot escape the pass's activity watch.
- Reject contradictory deduplication descriptors in remote catalog deltas and
  snapshots before they can establish restore, compaction or GC authority.
- Normalize cloud namespace prefixes consistently for uploads, reads and
  paginated listings. Leading or trailing slashes no longer produce listed
  keys that point at a different object on subsequent operations; listings
  outside the configured namespace are rejected.
- Prove shared-content garbage collection once per pass. Tier-2 GC now reads
  the remote catalog and the keystore once for a whole batch of unreferenced
  records, and does so without pausing uploads or cold restores. It previously
  repeated both reads for every record while holding the writer drain, and
  could not finish on a keystore of more than a few thousand keys. Blocked
  records are retried with back-off and no longer starve the others, what
  blocked a record is remembered, and each pass logs why it retained a record
  and a summary of what it did.
- Create the manifest database owner-only and remove world access from an
  existing one. In the packaged layout the state directory is searchable by
  every local account, which exposed tracked depot paths and content hashes.
- Stop the verifier from pointing the Perforce client's enviro file at
  `/dev/null`. The client rewrites that file by renaming a new one over it, so
  `objectveil-verify` run as root replaced the host's null device with a
  regular file. The client is now given a path that cannot exist.
- Reject an Azure backend without `account_name`, and an S3 backend with only
  one of `access_key` and `secret_key`, when the configuration is loaded.
- Refuse Debian package removal while the service or a Perforce server is
  running, as the RPM already did; removal no longer stops the service. The
  Debian package now depends on `ca-certificates`.
- Reach the EC2 metadata service directly for the cross-region warning, whatever
  proxy the environment configures.
- Correct the example configurations, which a test now loads through the real
  parser. The packaged example manages the Perforce depots directory.
- Bring the operating guides in line with the implementation: credential
  sources, validation rules, defaults, hot-reloadable fields, metrics, the
  built-in developer license and post-expiry behavior. Remove build-workspace
  instructions and the socket readiness step that no shipped tool can perform.
- Update `rustix` past RUSTSEC-2026-0486, and stop declaring the proprietary
  workspace crates as MIT-licensed.

## 7.0.0

- Require explicit native configuration and namespace identities, paired remote
  role markers, versioned protocol envelopes and authenticated catalog format.
- Add `objectveil-initialize` for explicit local archive-root ownership.
- Bind license signatures to the product, envelope and claims; preserve
  entitlement and authenticated trial identity through verified conversion.
- Treat object keys as opaque on NFS to prevent archive/control path collisions.
- Use the cache storage paths for migration packing, encryption, deduplication,
  multipart uploads and independent cold-read verification.

- Require complete catalog authority before eviction or cold restoration; retain
  recoverable payloads when deletion safety cannot be proved.
- Bound aggregate packing memory and startup recovery buffers, and preserve
  source evidence when backend metadata or state files are invalid.
- Preserve installation licensing anchors and identity across migration jobs.

Release acceptance is recorded separately for the exact source commit and
artifact hashes. Check the published validation receipt and checksums; a source
snapshot alone is not release acceptance.
See [upgrading](docs/upgrading.md) before changing persisted formats.
