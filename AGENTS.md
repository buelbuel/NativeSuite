# NativeSuite

- Maintain NativeInterface, NativeEconomy and NativeVersus in separate repositories. Each owns its settings, dependencies, version and release. Keep this repository an index.
- Check Forever’s FrameXML and API documentation. Prefer Blizzard templates, settings controls and Edit Mode conventions.
- Update on relevant events. Coalesce bursts and limit per-frame work to visible interactions that require it.
- Preserve secure handlers and protected attributes. Defer restricted changes until combat ends. Treat secret or unavailable values as unknown.
- Keep READMEs focused on installation and use. Retain attribution and safety warnings.
- Test each addon separately. Use the TOC version for its tag. Package only installable directories from the release commit with `git archive --format=zip`. Include the parent and all four modules for NativeInterface.
- Attach ZIPs to GitHub Releases and verify downloaded sizes and SHA-256 hashes. Use the same ZIP for CurseForge. Keep generated files out of Git and companion binaries out of addon archives.
