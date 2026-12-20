# Theme extension development archive — 2026-12-20

Five optional extensions approved for development. R9 is the recorded extension build; Better Default 2.0 R9o is the companion test candidate. Release separately only after Better Default 2.0 is ready and extension compatibility has been qualified.

| Extension | PC | Mobile | Scope |
|---|---|---|---|
| Encounter Counter Artwork | Yes | Yes | Tracker art and icon |
| Login Backgrounds | Yes | Yes | Login artwork |
| Transparent Battle HUD | Yes | Yes | Battle HUD and action backgrounds |
| Window Size Customizer | Yes | No | Bag, Pokédex and matchmaking size targets |
| Location HUD | Yes | Yes | Dynamic location/status background |

A prior owner test reported all PC extensions appearing and settings responding on the default theme with all enabled. R9o static coverage: 21 PC and 16 mobile target overrides, no exact direct target collision; runtime interactions still require individual and combined retests.

## Compatibility qualification

1. Stock theme without extensions.
2. Better Default without extensions.
3. Enable one extension at a time on stock and Better Default; inspect every setting, reset behavior and restart persistence.
4. Enable all platform-compatible extensions, reverse order where possible, then disable individually. Check assets, namespaced constants, inherited overrides and setting interactions.
5. Test compact/expanded tracker, login, battle solo/horde, window resizing and simultaneous location statuses. Mobile: landscape, touch target and scaling checks.
6. Only approve independently verified packages.

[PC override map](r9/PC-EXTENSION-MAP.csv) · [Mobile override map](r9/MOBILE-EXTENSION-MAP.csv) · [Recorded checksums and evidence](r9/VERIFICATION.json)

Installable candidates, source kits and artwork stay in private storage until release approval. No extension release was created by this checkpoint.

## Branch workflow

- `main`: approved, published code, documentation and releases.
- `develop`: ongoing development, research, testing, and candidate preparation. Publicly visible; not a private branch.
- Use additional branches only for isolated work that requires them. Preserve existing historical branches.
- Never treat a development commit as a release. Record the exact candidate and verification evidence; obtain owner approval before merging or publishing.
- Preserve stable README, release versions and downloads on main. Use project-specific instructions when stricter.
- Keep raw client dumps, ROMs, personal recordings, credentials and unpublished binary candidates out of public commits. The owner retains private build archives. Record filenames, checksums and test status here.

## Test record format

| Field | Record |
|---|---|
| Candidate | Exact version / commit |
| Platform | OS, client revision, UI scale |
| Package | Filename, SHA-256 |
| Changes | Scope and relevant files |
| Static validation | Checks performed, result, limitations |
| Runtime validation | Steps, screenshots or approved evidence, pass/fail |
| Regression | Expected vs actual and affected scope |
| Publication | Pending owner approval / approved exact candidate |

Do not label unrun tests as passed.