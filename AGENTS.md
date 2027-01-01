# AGENTS.md

Instructions for agents (Claude, Codex, Copilot and others) working in this repo.

## M4A Atmos to MKV FUSE

The Rust filesystem exposes selected `.m4a` files as read-only virtual `.mkv` files. Compose
serves the mount over WebDAV. Follow the path affected by your change.

- `src/main.rs` uses `src/config.rs` for CLI paths, scans before mounting and builds the inode tree.
  `src/media.rs` uses ffprobe to require EAC3 audio and an Atmos or JOC marker. A failed probe
  warns and skips that file. Restart to discover new media.
- `src/fs.rs` serves directory entries, attributes and reads. Even a file attribute request
  can trigger `src/transcode.rs` to generate the MKV for its exact size. FFmpeg combines a
  still image with copied audio. `src/process.rs` handles child timeouts.
- Keep CLI options, `scripts/m4a-atmos-webdav`, `docker-compose.yml`, `Dockerfile` and
  `README.md` consistent. Use `anyhow` context, `log` and appropriate FUSE errors. Keep
  secrets, personal names, private media paths, host settings and internal infrastructure out
  of files, commits and GitHub posts. Use Cargo to update `Cargo.lock` with deliberate dependency
  changes. Preserve the generated Oxide block and the `CLAUDE.md` import of this guide.

## Setup and validation

- **Docker development** — Install Docker with Compose v2 and Just. Run `just check` for a
  quick build check, `just fmt` to format and `just ci` for format checking, lint and tests.
  `just build` builds the runtime image with a locked release build.
- **Linux host** — Use stable Rust (edition 2024) with rustfmt and Clippy. On Debian install
  `libfuse3-dev` and `pkg-config` with apt. For a focused regression run
  `cargo test --locked --lib cached_read_slice_honors_offset_and_size`. Check the test count.
  Add unit tests alongside the module using temporary files and the existing runner or cache
  fakes. They do not exercise a live mount.
- **Full CI** — Match `.github/workflows/test.yml` on pull requests and main pushes.
  Run `cargo fmt --all -- --check`, `cargo clippy --locked --all-targets --all-features -- -D warnings`
  and `cargo test --locked --all-targets --all-features`. The Docker lint and test recipes
  omit `--locked`.
- **Runtime smoke test** — Use an isolated Linux host with Docker FUSE support and disposable
  media. Review the Compose privileges first. The service uses `/dev/fuse`, `SYS_ADMIN` and
  unconfined AppArmor and publishes unauthenticated WebDAV on all interfaces at port 9090.
  Keep the network isolated. Run `just up` with eligible media under `sample/`, inspect
  `just logs` and browse `http://localhost:9090/`. Check relative paths, read-only access,
  MKV length, audio and video streams with ffprobe and repeated range reads against the
  cache. Run `just down` afterward. For speed comparisons measure startup scan, first access
  and warm reads separately on the same inputs.

## Code Review Rules

Report concrete regressions with the triggering input, affected path, impact and missing test.

- Flag source writes, following links outside the source, lost relative directories or
  collisions that overwrite entries instead of suffixing names. Test mixed-case extensions,
  malformed probe JSON, non-EAC3 audio and misleading substrings in tags.
- Check multi-stream inputs against FFmpeg's `1:a:0` mapping. Flag loss of the Atmos track,
  audio re-encoding, broken black-frame fallback when cover extraction fails, or use of
  FFmpeg-only options such as `-nostdin` with ffprobe.
- Check cache keys against source path, size and modification time. Flag duplicate work
  on concurrent misses, locks that serialize unrelated conversions, leaked scratch files
  and partial outputs visible before atomic rename. Trace child failures, full pipes and
  timeouts through cleanup and reaping.
- Check inode lookup, directory offsets, reads near and beyond EOF and write rejection.
  Flag reporting source size for MKV content, allocating an entire file for a range read,
  or treating conversion errors as successful empty reads.
- Flag serving WebDAV before the mount is ready, losing read-only flags or broadening
  privileges. Preserve the `[self-hosted, home-linux-any]` CI labels, same-repository check and trusted
  association or author/actor/trigger checks.

## Development Workflow and Definition of Done

Apply the Appz4Fun lifecycle to every repository change, including docs, dependencies, fixes,
features, refactors and performance work. Respect explicit narrower scope such as local-only,
review-only, no merge or no deployment. Within authorization own delivery end to end. Decide
routine matters independently and continue through waits, corrections and verification.

1. **Claim before implementation.** Search GitHub issues, existing work, branches and PRs.
   Coordinate with the current owner and avoid duplication. Reuse an appropriate issue or create
   one with a meaningful title, problem, expected behavior, acceptance criteria and reproduction
   steps for bugs where applicable. Comment that you are working on it. Claim only the current
   queue item and reference it throughout delivery.
2. **Start current.** Inspect `git status`, preserve all unrelated and uncommitted work, fetch
   origin and create a dedicated branch following repository naming conventions from the latest
   `origin/main`. Isolate concurrent or unrelated work in a separate worktree. Never interfere
   with another contributor's branch or push development changes directly to main.
3. **Plan and implement.** Check acceptance criteria against the implementation, tests, downstream
   dependencies and compatibility risks. For complex work plan implementation and validation first.
   Fix the root cause. Follow existing architecture and conventions with straightforward, maintainable
   production code. Avoid unrelated refactors and unnecessary dependencies. Preserve compatibility
   unless a break is explicitly authorized. Handle edge cases and failures, preserve observability,
   privacy, security and data integrity, update affected docs and examples and remove debug code.
4. **Validate locally.** Run applicable formatting, lint, static and type checks, builds, unit,
   integration, end-to-end, regression, coverage, platform and performance checks above or in the
   affected component. Add or update tests. For bugs reproduce and show the regression test failing
   before the fix where practical, then passing. Test features with normal, invalid, boundary and
   failure inputs and existing integrations. For performance compare baseline and candidate with
   equivalent hardware and inputs, measure improvement and check correctness and resource use.
   Investigate unexpected failures, distinguish pre-existing problems, fix regressions and rerun
   affected checks. Report skipped, unavailable and failed checks accurately.
5. **Self-review before committing.** Read the entire diff against acceptance criteria. Check for
   unintended behavior, unrelated files, sensitive data, generated artifacts and missing tests or
   documentation. Run `git diff --check` and correct issues. Stage only task changes.
6. **Commit and publish.** Use descriptive messages following repository conventions. Sign
   commits when required or configured. Push the branch to GitHub and verify the expected
   remote commits and head. Never overwrite anyone else's work.
7. **Open a focused PR to main.** Use a descriptive title and link the issue. Explain the problem,
   implementation, architectural decisions, validation, compatibility and remaining risks. Include
   measurements for performance work and screenshots or demos for visual changes.
8. **Obtain independent review.** Request Codex review on the published head unless automatic or
   existing review already covers it or is running. Avoid duplicate requests. Run review and CI
   concurrently when practical. Wait for completed review and verify the exact SHA. Self-review,
   timeouts and silence never count. Only if Codex is demonstrably unavailable, malfunctioning or
   out of tokens, use an independent cleanroom reviewer in a fresh context. Give them the original
   issue and criteria. Have them read applicable instructions, inspect the full changes, surrounding
   code and tests, independently assess correctness and regressions and report actionable findings
   without the implementer's conclusions. Record the fallback reason and results in the PR.
9. **Address every human and automated comment.** Investigate each. Fix valid findings, add
   regression coverage where applicable, revalidate, commit and push, then reply directly explaining
   the fix. Verify disputed behavior and reply with supporting evidence. Resolve each thread only
   after addressing it. Acknowledge general comments even when GitHub offers no resolution control.
   After each push verify the remote head, obtain fresh independent review and repeat until the
   latest revision is reviewed, all findings addressed, all comments answered and all threads resolved.
10. **Require green CI/CD.** Monitor every applicable check to successful completion. Read actual
    failure logs, investigate flakiness instead of blind retries, fix causes, revalidate and push
    corrections through review. Resume after monitoring timeouts. Never weaken tests, skip required
    checks or bypass protections or approvals.
11. **Recheck immediately before merge.** Fetch origin, verify the branch includes latest main
    and check for conflicts. If main moved, update the branch, resolve conflicts carefully, rerun
    affected local checks and repeat publication, independent review and CI. Repeat if another PR
    lands first. Confirm the current head is the reviewed and validated SHA, all feedback is handled,
    checks are green, required approvals and protections are satisfied and the PR is mergeable.
12. **Squash through GitHub.** Use server-side Squash and merge into main via GitHub UI, API or CLI
    with a meaningful title and description. Never squash locally, push a local merge to main or
    use administrative overrides. Confirm GitHub reports the PR merged.
13. **Verify delivery.** Record the squash SHA, fetch remote main and verify the commit, GitHub
    signature and expected content there. Monitor applicable post-merge workflows through success.
    Investigate and address failures through this workflow. Do not initiate extra deployments
    outside scope or claim deployment without verifying it.
14. **Close the issue.** Even after automatic closure, comment on the original issue with the
    change, cause where relevant, how it works, validation results, behavior or performance impact,
    PR link, squash SHA and follow-ups. Close it after verification and confirm closed status.

### Definition of Done

Check every applicable item before declaring delivery complete.

- [ ] Issue identified and claimed by comment. Dedicated branch started from current main.
- [ ] Implementation and acceptance criteria complete. Tests and docs updated as needed.
- [ ] Local validation passed and entire diff self-reviewed. Commits pushed and PR linked.
- [ ] Latest head independently reviewed. Findings addressed, comments answered and threads resolved.
- [ ] Latest main included, CI/CD green, protections and required approvals satisfied.
- [ ] GitHub squash merged, SHA and changes verified on remote main and post-merge checks passed.
- [ ] Completion posted and issue confirmed closed.
- [ ] Final report delivered with issue and PR URLs, changes, tests and results, independent review
      outcome, findings and resolutions, CI/CD status, squash SHA, merge verification, issue status
      and remaining limitations or follow-ups.

If genuinely blocked, report completed work, the blocker, attempts, remaining work and required
intervention. Keep ownership through routine waits and never report incomplete work as done.

<!-- oxide:start -->
## Design system (Oxide)

This project is part of [Appz4Fun](https://github.com/Appz4Fun) and follows its shared design system,
**[Oxide](https://appz4fun.github.io/design-system.html)**. Every docs site, README, web UI, picture and diagram here uses it.
This section is generated by `tools/agents_section.py` in
[Appz4Fun/appz4fun.github.io](https://github.com/Appz4Fun/appz4fun.github.io), so change it there, not here.

- **Identity:** product id `atmos-fuse`, metal **Cinnabar**. The accent is `#a3283f` in the light theme
  and `#f48ba0` in the dark theme. Use it only for links, the primary action and this product's mark.
- **Base palette:** paper `#f7f4ef` / `#12100e`, surface `#ffffff` / `#1b1714`, ink `#1c1916` / `#f1eae2`,
  muted `#5c534b` / `#b3a79b`, lines `#e4dcd2` / `#352e28` (light / dark).
- **State colors mean the same in every product:** patina `#1d6f60` / `#6cc9b4` healthy or done, steel
  `#3d5a73` / `#9ab8d1` note or reference, amber `#8a5a00` / `#e3b45a` needs attention, ember `#b02a1f` /
  `#f2867a` failure or danger. Don't use the product accent for state, and don't add other accent colors.
- **Contrast:** every text color must pass WCAG AA (4.5:1) on its background in both light and dark themes.
- **Web pages and docs sites:** link `https://appz4fun.github.io/oxide/oxide.css` and set `data-product="atmos-fuse"` on `<html>`.
  Use `var(--accent)`, `var(--accent-soft)` and the semantic tokens instead of hard-coded hex values. On MkDocs
  Material or VitePress, set the theme's primary/brand color to the accent pair above instead of a stock palette.
- **Type and shape:** the system font stack for text and `ui-monospace` for labels, eyebrows, tags and code.
  Radius 10 px for panels and 6 px for controls, 1 px borders, and shadows only on hover or floating panels.
- **Mark:** the hexagon glyph at `https://appz4fun.github.io/assets/glyphs/atmos-fuse.svg` (`atmos-fuse-dark.svg` on dark backgrounds).
  Use it as the favicon and masthead logo. Don't redraw it or invent a new logo.
- **README:** the product card is `https://appz4fun.github.io/assets/cards/atmos-fuse-light.svg` and `-dark.svg` (small). Embed it with
  `<picture>` and `width="49%"` as shown in the design-system docs. Color shields with the light accent,
  for example `https://img.shields.io/badge/docs-site-a3283f`.
- **Diagrams:** Mermaid `classDef`s and charts use the accent for the main path, the state colors for outcomes
  and muted ink for everything else.
- **Writing:** plain and functional, using GitHub alert syntax (`> [!NOTE]`, `> [!WARNING]`) for callouts.
- **Changing the name, tagline, metal or card:** edit `oxide/products.json` in Appz4Fun/appz4fun.github.io and
  run `python3 tools/build.py`. It regenerates the cards, CSS and org READMEs, and fails on AA contrast.
<!-- oxide:end -->
