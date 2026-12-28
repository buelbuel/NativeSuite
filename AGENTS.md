# NativeSuite

A feature should solve a concrete gameplay, usability or information problem.

Visual consistency is desirable within our own interfaces, but it does not justify expanding into unrelated Blizzard systems.

Do not turn every visible inconsistency into another development task.

- Maintain the index, architecture, manual checks and visual reference here. Each product owns its own release, version, settings, appearance and runtime. No synchronized release requirement, shared addon, coordinated category, skin provider or global UI restyling.
- Check Forever FrameXML and API documentation. Favor event-driven changes and bounded updates. Respect secret values, combat restrictions and secure handlers. Do not hook damage-meter rows or modify protected action buttons.
- Preserve development snapshots, the recovered map, archived experiments and old releases. No forced updates, compatibility scaffolding or migration frameworks.
- The owner verifies runtime behavior in Forever. Keep critical defects open until verified. Use source review, syntax checks and package inspection. No CI/CD, GitHub Actions, automated test suites, test harnesses or benchmarks.
- Package each product separately from a verified commit using its TOC version and installable directories. No generated ZIPs or binaries in Git. Keep companion downloads separate. Retain attribution, safety warnings and user artwork. Do not merge or publish unverified work.
