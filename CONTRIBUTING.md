# Contributing to AI-OS

## Current contribution boundary

AI-OS is a research prototype. The reviewed default branch has no root `LICENSE` file, so it does not currently grant general open-source permission to use, modify or redistribute the project. Until the owner selects and publishes a licence and contributor terms, please open issues for feedback, reproducible bug reports and architecture review only. Do not submit code, plugins, documentation, datasets or assets intended for redistribution.

## Security review priorities

The plugin runner's CPU timeout and memory monitoring are best-effort controls; they are not a hostile-code sandbox. A plugin may have access to process, filesystem, network and credential surfaces not contained by these controls. Docker can improve isolation only when its daemon, mounts, capabilities, namespaces, network policy, resource limits and image provenance are configured and tested against a stated threat model. Do not describe a sandbox as secure based solely on the presence of a timeout or Docker flag.

Reviewers should focus on:
- Deny-by-default plugin permissions and server-side enforcement.
- Process lifecycle, child-process cleanup and timeout race conditions.
- Filesystem/network/exec isolation and symlink/path traversal.
- Secret handling, redaction and keyring failure paths.
- Authentication, RPC input validation and privilege boundaries.
- Reproducible tests across Linux, macOS and Windows where supported.

## AI-assisted work

Disclose tools/models used, affected files/sections, human review performed and exact test commands/results. Contributors remain accountable for correctness, security and licensing/provenance. Do not submit unreviewed bulk-generated changes or fabricated evidence.

## Validation gate

The latest observed CI run `21617982729` failed. The historical GitHub Actions job logs are no longer downloadable (GitHub returned 410), so the exact failure cause could not be verified during this pass. Run current CI on the exact candidate commit before considering the project recruitment-ready. A successful unit test run alone does not establish safe plugin isolation or OS-level guarantees.
