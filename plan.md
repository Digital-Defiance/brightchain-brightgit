# BrightGit implementation plan

**Status** · Proposed v1 design

BrightGit hosts native Git repositories on BrightChain. A stock Git client can clone, fetch, and push directly to `https://node.example/git/team/project.git`. BrightGit uses upstream Git for the wire protocol and repository semantics, and BrightChain's Owner Free Filesystem (OFF) for durable repository data.

BrightGit owns its repository container. It shares BrightChain identity, storage, and encryption primitives where they meet the contracts below. Burnbag is an integration for sealed exports and offline transfer. A verified, self-contained `git bundle` for a selected ref set can be sealed in Burnbag and cloned with stock Git after opening. Repository access policy, credentials, and out-of-band assets require their own backup.

## Architecture

```text
Stock Git client
  -> BrightChain HTTPS route and repository authorization
  -> upstream Git running against a native bare repository view
     -> fetch from a committed generation in the serving cache
     -> push into an isolated staging view
        -> persist new pack and index bytes in OFF
        -> conditionally publish refs and the pack catalog together
        -> return Git's original push report
```

### BrightChain integration

- The management API provisions a stable repository ID, assigns a pool and an authorized namespace, and administers repository settings, membership, and credentials. The URL resolves to the ID. A rename changes the URL mapping and preserves the ID, generation, and storage scope.
- Mount the Smart HTTP router at `/git` on the node's HTTPS origin, before the SPA fallback. Accept `GET …/info/refs?service=git-upload-pack`, `GET …/info/refs?service=git-receive-pack`, and the corresponding binary service `POST`s. Check read or write permission on each request, including discovery. Use repository-scoped tokens over HTTPS Basic for stock-client authentication. Resolve tokens to BrightChain members and separate read and write scopes. Public repositories can allow anonymous reads.
- Invoke upstream `git http-backend` using a trusted repository directory derived from the resolved ID. Preserve the CGI status and headers, forward `Git-Protocol`, `Content-Type`, and `Content-Encoding` as appropriate, and stream the request with backpressure. Disable dumb HTTP access with `http.getanyfile=false`. Run Git under a restricted service account with server-owned Git configuration, hooks, and resource limits. Use bounded temporary storage for receive-pack output while the push is being committed. Stream fetch output as Git produces it.
- Keep product-specific code, format fixtures, and interoperability tests in `brightchain-brightgit/`. Keep generic OFF improvements and shared app/client contracts in `brightchain-lib`, and BrightChain's Express adapter and subsystem wiring in `brightchain-api-lib`. The host supplies repository identity and policy, scoped block access, keys, and the durable publication service. Mount the HTTP handler during app routing setup and return service-unavailable while an enabled subsystem initializes. Include a tested upstream Git release in the enabled runtime image.
- Initial deployment uses one authoritative node per repository and a case-sensitive serving filesystem. SSH can use the same authorization, staging, and publication services. A future SSH gateway must gate the final push report while allowing native protocol negotiation to proceed.

[Git Smart HTTP](https://git-scm.com/docs/gitprotocol-http) · [Git HTTP backend](https://git-scm.com/docs/git-http-backend) · [Git repository layout](https://git-scm.com/docs/gitrepository-layout)

## Container format v1

The current publication pointer selects one immutable **generation**. A generation fixes the native Git `HEAD`, all repository refs, and the catalog of packs needed to recover those refs. A bare Git directory materializes this state for serving and can be rebuilt from the pointer, key material where applicable, and OFF. The directory that holds the publication pointer is durable and separate from the disposable serving cache.

### Encoding and identities

- Encode metadata as ASCII `BGIT`, one version byte (`0x01`), one record-kind byte, and one canonical BrightSON document. Use BrightSON byte strings for binary IDs and raw Git ref names. Lengths, offsets, and generation numbers are nonnegative BrightSON integers, handled as `bigint` with a maximum of `2^63 - 1`. Require exact fields for each kind and reject unsupported versions, noncanonical bytes, duplicate keys, invalid lengths, and trailing data.
- The repository ID is a stable 16-byte UUID. Git object IDs and native pack checksums are 20 bytes for `sha1` and 32 bytes for `sha256`. `objectFormat` applies to the entire repository and is fixed at creation. Start with SHA-1 interoperability and enable SHA-256 after its native client matrix passes. Preserve native Git object bytes, including original commit and tag signatures.
- A `StoredRef` has `bytes`, `digest`, and `locator`. The digest is 64 raw bytes of SHA3-512 over the exact logical plaintext. The locator contains the physical block size and ordered component IDs `[storedData, randomizer1, randomizer2]`, with optional parity IDs grouped by component and optional `keyVersion` for sealed records. Component IDs are 64-byte checksums over full physical blocks. The pool recorded in the publication pointer scopes every locator in that repository. A plaintext digest verifies a reconstruction. The locator supplies the information needed to perform it.
- Use `null` for an empty tree root. Bound each metadata record to 16 KiB including the header. Target payloads that fit existing 4 KiB physical blocks for common metadata pages, allowing larger physical blocks when a valid record needs one. Reject out-of-bounds records before publication. Set the codec limits and fixtures before freezing the format.

| Kind | Record | Required content |
| --- | --- | --- |
| `0x00` | Publication pointer | `repoId`, `generation`, `poolId`, `root` (`StoredRef`). The pointer is held in the authorized publication service and bootstraps OFF resolution. |
| `0x01` | Generation | `repoId`, `generation`, `objectFormat`, `head`, `refs`, `packs`. `head` carries exactly one of `oid` or `target`, and the two tree roots are `StoredRef` or `null`. |
| `0x02` | Ref leaf | `entries`, sorted by the unsigned bytes of `name`. Each entry has `name` and exactly one of `oid` or `target`. |
| `0x03` | Ref branch | `children`, sorted by the first ref name in each child. Each child has `firstKey` and `ref`. |
| `0x04` | Pack leaf | `entries`, sorted by native pack checksum. Each entry has `checksum`, `pack`, and `index`. A file descriptor has `bytes`, `digest`, and `manifest` (`StoredRef`). |
| `0x05` | Pack branch | `children`, sorted by the first pack checksum in each child. Each child has `firstKey` and `ref`. |
| `0x06` | Blob leaf | `frames`, a nonempty array of `StoredRef`s in file order. The logical frame lengths determine their consecutive byte spans. |
| `0x07` | Blob branch | `children` in file order. Each has a positive `span` and `ref`. Spans are relative to the start of the parent and occupy consecutive intervals in child order. |

Validate the record kind and scope at each link. A generation's ID and sequence must match the pointer that selects it. Provision generation zero and increment it by one per publication. For keyed pages require unique keys and nonoverlapping child ranges that match their declared first keys. For blob pages require the frame and child lengths to cover the associated file exactly. Bound tree depth and reject cycles and invalid cross-links. An empty repository can have symbolic `HEAD` targeting an unborn default branch. Keep Git ref names as bytes through enumeration, validation, and restoration, including the Git subprocess boundary. Use native checks for ref validity and connectivity. A pack descriptor must identify a complete native pack/index pair. An incoming thin pack becomes eligible after Git resolves its delta bases and installs the final pair.

[Git pack and index format](https://git-scm.com/docs/gitformat-pack) · [Git ref validation](https://git-scm.com/docs/git-check-ref-format) · [Thin-pack conversion](https://git-scm.com/docs/git-index-pack)

### OFF and private storage

- Write packs and indexes as bounded streams. Choose frame size independently of the Git file layout. Start the prototype with sequential payload framing that fits in 1 MiB OFF blocks, using smaller supported blocks where useful. Record exact lengths in the manifest. Offset-to-frame lookup should visit the pages for the requested interval. The first serving implementation hydrates complete packs into a local cache, so sparse range reads can be measured before using them on the service path.
- For a v1 tuple, pad the stored frame to its physical block size and XOR it with two randomizer blocks of that size. Persist all components with BrightChain block storage. Verify component checksums and sizes on read, reconstruct and remove padding using the recorded length, then verify the plaintext digest. Apply the same pattern to metadata records. Keep put and read concurrency bounded and preserve stream order. Prototype against real pooled storage, and verify the selected adapter's durable write barrier before treating completion as publication-safe.
- Keep private manifests, recipes, and bare cache data inside the repository's authorization boundary. Seal each private record and frame independently with a repository-scoped AEAD key before whitening. Bind the repository ID, logical data type, key version, plaintext length, and digest to authentication. Use the existing key management and cryptographic primitives, and freeze the private envelope and test vectors before enabling private storage. Account for framing and encryption overhead when choosing the physical block size. Store the publication pointer and key references through the protected control plane.
- Scope pack reuse and caches to the repository or its authorized storage domain. Git object IDs provide lookup, and read permission comes from BrightChain. Branch restrictions govern writes. Repositories are the confidentiality boundary for Git history.
- Use BrightDB's attachment manifest as the streaming reference. The existing CBL stream emits placeholder bytes, and the tuple stream needs ordered, awaited writes and bounded randomness generation. The pooled BrightDB profile can store raw or encrypted blocks and uses a no-op block sync. Implement or harden the OFF adapter and verify that the reader reconstructs from durable components.

BrightChain implementation references include `brightchain-db/src/lib/v2/attachments.ts`, `brightchain-db/src/lib/v2/brightchain-storage.ts`, `brightchain-lib/src/lib/cblStream.ts`, and `brightchain-lib/src/lib/services/tupleStorageService.ts`.

## Push, fetch, and maintenance

### Publish a push

1. Authenticate and authorize the push. Serialize writes for the repository, load its current committed generation, and create a private staging view. Reuse pinned immutable pack files in that view and isolate its writable refs, objects, and maintenance state.
2. Run upstream `receive-pack` through Smart HTTP. Enable `receive.fsckObjects`, set `receive.unpackLimit=0` to keep even small pushes packed, and set `receive.autogc=false`. Run server-owned branch policy checks before accepting updates. Drain the CGI response into a bounded spool and hold the HTTP response until the publication outcome is known.
3. Compare the staged refs with the starting generation to determine what Git accepted. A non-atomic push can accept a subset of refs. `--atomic` preserves all-or-none behavior. A zero process exit alone cannot establish which refs changed. When Git completes the protocol with no accepted changes, return its original report and discard the staging state. If the subprocess or protocol fails before a complete report, discard staging and return a transport error.
4. Stream any newly required finalized `.pack` and `.idx` files into OFF. Write the new refs, pack catalog, and generation records. Pin in-flight data and wait for durable storage of the complete graph. Recheck permissions if policy can change during the push.
5. Publish the new pointer by comparing the expected generation and root under a durable writer lock. For the first local deployment, sync new data and directory entries, write and sync a same-filesystem temporary pointer, atomically replace the pointer, and sync its parent directory. Make the generation visible to serving readers and release Git's original push report after publication is confirmed.
6. On a known failure before publication, preserve the previous generation and return a transport error. If the publication outcome is uncertain, reconcile from the authoritative pointer before proceeding. If the client disconnects after the commit, retain the new generation. The next Git operation can rediscover the refs.

Use the durable sync and rename sequence in `brightchain-db/src/lib/v2/disk-store.ts` as a reference. BrightChain's current timestamp-based head registry is unsuitable for publication of Git refs. A future multi-node writer requires fencing or a strongly consistent conditional write, together with an explicit replication policy for both the pointer and the bytes it selects.

[Git receive-pack](https://git-scm.com/docs/git-receive-pack) · [Git push result](https://git-scm.com/docs/gitprotocol-pack#_report_status)

### Serve a fetch or recover a cache

Resolve the committed generation. If its bare view is cold, stream and verify the required pack/index pairs into temporary files, compare their native checksums, restore refs and `HEAD`, then make the completed view available to `upload-pack`. A warm update can reuse verified local packs and hydrate only missing ones. Pin the serving generation while Git reads it. Recent superseded data needs a grace period for clients negotiating across Smart HTTP requests. Checkpoint and back up the publication pointer and private key references independently of the disposable cache.

### Repack and reclaim

Run native Git maintenance against a staged view and publish the resulting pack catalog as a new generation using the same write path. Garbage collection traces current and explicitly retained generations, active readers, and pending writes through every tuple component and parity reference. Reclaim unreferenced data after the grace period. A ref deletion updates the published ref map immediately, while retention determines when old objects can be collected. Established Git clients may still hold earlier clones.

## Implementation milestones

1. **Native HTTPS slice.** Wire the repository service, scoped credentials, discovery, and RPCs through the BrightChain origin using a test bare repository. Prove fresh clone, fetch, push, annotated tags, branch creation and deletion, and normal versus atomic multi-ref updates. Exercise both public and private authorization and a non-fast-forward race.
2. **OFF storage and codec.** Build the deterministic records, ordered chunk streaming, tuple reconstruction, and integrity checks. Add golden fixtures for empty repositories, multiple pages, native pack/index files, ref names as bytes, wrong checksums, truncated recipes, and unsupported versions. Verify bounded memory for large packs and the backend's disk durability contract.
3. **Authoritative publication.** Add isolated staging, the filesystem-backed compare-and-swap pointer, publish-before-ack, cache hydration, and recovery. Inject a process stop after pack write, before pointer replacement, and after publication before the reply. Compare all acknowledged refs after restart and confirm that conflicting pushes cannot overwrite a newer generation. Include private frame integrity and cross-repository access tests before enabling private storage.
4. **Operations and scale.** Measure warm clone and fetch, cold hydration, small and large push acknowledgement latency, OFF reads and writes, physical amplification, and peak memory. Exercise repack, cache eviction, and garbage collection with live readers. Add SSH, read replicas, fenced writer failover, and sealed Burnbag exports on this base. Track those capabilities independently of the initial HTTPS release.

### Release gate

Push branches and tags with stock Git over the real BrightChain HTTPS route. Record the acknowledged refs and `HEAD`, stop the node, delete its serving cache, and restart. Run `git clone --mirror` from the same URL, compare its refs and `HEAD` against the acknowledged state, and run `git fsck --full`. Repeat with a failed publication and a dropped reply after a successful publication. Published state must correspond to one complete durable generation in every case.

Local experiments established the native behavior in staging, including partial and atomic push results. A pack generated from BrightChain's reachable history was about 86.7 MiB, while a simulated catch-up from 12 commits behind produced a 169 KiB thin pack. Those figures motivate preserving packs, keeping caches warm, and writing only newly required data. Live HTTPS, OFF throughput, and the recovery gate remain implementation work.
