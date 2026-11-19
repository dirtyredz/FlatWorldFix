# Working on FlatWorldFix

NeoForge 1.21.1 / 21.1.265, ModDevGradle 2.0.148, Java 21. Version lives only in gradle.properties.
Read STRUCTURE.md and docs/DECISIONS.md before changing selection or persistence.

- Fast gate: `./gradlew test build verifyReleaseJar`; Gradle dependency and asset resolution is allowed.
- Named headless proof: see docs/VERIFY.md. Never run a visible client.
- Game/server checks run one at a time, BelowNormal; stop every started process.
- Java: src/main/java/io/github/dirtyredz/flatworldfix; tests stay in their own source sets.
- Shared wrapper/git files come byte-for-byte from the workspace tools/mod-template.
- No instance writes or publishing. Do not edit Docket items by hand.
