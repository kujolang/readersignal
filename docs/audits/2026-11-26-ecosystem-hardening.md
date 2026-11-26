# ReaderSignal hardening

The baseline was public main `512963e5112038f1169cc6a69982dbd3b137040a`. On macOS x64 the checksum-verified Kujo 1.6.0 build passed the native capability probe and all 225 assertions in `scripts/validate.sh`. The repository's developer-specific release binary was absent. The existing hosted gate builds the pinned compatible Kujo source revision.

| Area | Finding and change |
| --- | --- |
| Audit evidence | A validation page formerly read and parsed a record, then reopened it to hash the path. Validation now keeps the digest from the same bounded source bytes it parsed. Normal listing responses retain their existing shape. |
| Page resource limits | Filter and malformed-record misses now count toward the page's read budget. A page stops after 8 MiB has been observed, with up to one additional bounded 1 MiB record. The existing 4 MiB retained record limit and continuation cursor still apply. |
| Outputs and state | Export checks a real parent and rejects existing nonregular files and dangling links before opening the output. Its native write stays beneath the admitted parent. State and write-intent preflight treat dangling entries as occupied. |
| Artifact and checkpoint integrity | Artifact hashing uses the inspected byte range and verifies the file's shape and size again afterward. Backup and restore check record fields and domain rules before exporting or publishing evidence. Trusted restore retains the exact record and creation event bytes and can recover metadata while its external artifact is offline. |
| Adoption and CI | The launcher resolves bounded symlink chains, so installation links work from another directory. CI uses its existing pinned runtime source with checkout credentials disabled. The security policy recognizes the current release. |

On the same 32-record filtered corpus, each record held 900,000 synthetic characters. Median first-page time decreased from 86 ms to 31 ms over five samples. Complete traversal visited the same 32 entries and ended at the same cursor. It now takes four pages at that record size. Peak process RSS for the benchmark, including complete traversal, was 16.8 MB before and 17.5 MB after.

Verification uses the full Kujo validation gate, the pinned-source hosted gate, and isolated Kennel install and lock replay. A valid fixture written and validated by the candidate and the public v0.3.0 tag retains the same checksum. The documented POSIX trusted-parent boundary still applies. The run exercised real process-crash recovery and native directory sync on the test filesystems. Deployment-specific power-loss certification requires evidence from the deployment storage.
