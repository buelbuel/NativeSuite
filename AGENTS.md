# NativeSuite

- Maintain NativeInterface, NativeEconomy and NativeVersus in separate repositories. Each owns its settings, dependencies, version and release. Keep this repository an index.
- Optimize for the current implementation only. No legacy compatibility, migration paths, historical release repair or preservation of obsolete code. Prefer clean changes and simple current builds.
- Check Forever’s FrameXML and API documentation. Prefer Blizzard templates, settings controls and Edit Mode conventions.
- Update on relevant events. Coalesce bursts and limit per-frame work to visible interactions that require it.
- Preserve secure handlers and protected attributes. Defer restricted changes until combat ends. Treat secret or unavailable values as unknown.
- Keep READMEs focused on installation and use. Retain attribution and safety warnings.
- The owner tests addons manually in the live Forever client. Do not add or maintain GitHub Actions, CI/CD workflows, automated test suites, regression tests, test harnesses or benchmarks. Do not make them release requirements. Use the TOC version for its tag. Package only installable directories from the release commit with `git archive --format=zip`. Include the parent and all four modules for NativeInterface.
- Put new ZIPs in GitHub Releases or provide them directly. Never commit generated archives or binaries. Do not repair historical releases. Use the same addon ZIP for CurseForge; keep companion binaries separate.
- Keep CurseForge summaries and descriptions in `curseforge/`, with user-provided artwork in `curseforge/logo/` and screenshots in `curseforge/gallery/`. Exclude all of these from installable ZIPs.
