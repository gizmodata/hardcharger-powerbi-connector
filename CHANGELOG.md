# Changelog

## [Unreleased]

## [v1.3.1] - 2026-12-24

### Fixed
- Bundle the Hardcharger ADBC driver 2.7.3. When a statement's answer was lost and the server had restarted before the driver sent it again, earlier drivers ran the statement a second time. Driver 2.7.3 fails with an error that says the statement may have run. Refreshes only read, so this matters for native queries that write.

## [v1.3.0] - 2026-11-20

### Changed
- Bundle the Hardcharger ADBC driver 2.7.0 and pass it the option names of the [ADBC driver style guide](https://adbc-drivers.org/building-drivers/style-guide.html): `hardcharger.auth.access_token` and `hardcharger.tls.skip_verify` (were `adbc.chargewire.*`, which 2.7.0 still reads but reports as deprecated). Connection settings and saved credentials are unchanged.

## [v1.2.1] - 2026-11-05

### Fixed
- Bundle the Hardcharger ADBC driver 2.4.0. After it lost a session (a server restart or an idle eviction), driver 2.3.0 could run the next statement again on its own in a new session: inside an SQL transaction (Hardcharger servers through 2.7.0 can answer `BEGIN` before their session document shows the transaction), or without the old session's `USE` and `SET`. 2.4.0 refuses to run it again in both cases.

## [v1.2.0] - 2026-11-05

### Changed
- Bundle the Hardcharger ADBC driver 2.3.0. Connecting to a stopped GizmoData Cloud cluster that is starting again (the server answers `server_resuming`) now waits for it, up to the driver's default of 10 minutes, instead of failing at once.
- CI runs the full test suite against Hardcharger 2.7.0, and the local `docker-compose.yml` fixture uses the same server version.

## [v1.1.0] - 2026-10-29

### Changed
- The connector now uses the Chargewire protocol: browser sign-in finds the server's Chargewire endpoint and still works with Hardcharger servers released before the rename. The Get Data port description and documentation name Chargewire. Connection settings and saved credentials are unchanged.
- Bundle the Hardcharger ADBC driver 2.1.0 and pass it the `adbc.chargewire.*` option keys. The driver still connects to Hardcharger servers released before the rename.
- CI runs the full test suite against Hardcharger 2.3.0.

## [v1.0.1] - 2026-10-23

### Added
- Hardcharger Power BI connector with Import, DirectQuery, hierarchical catalog/schema/table navigation and DuckDB query folding.
- Native Hardcharger ADBC 2.0.2 transport over Chargewire HTTP(S), username/password, bearer tokens and Power Query browser sign-in.
- Hardcharger branding throughout Get Data, documentation and the Windows MSI, using official Hardcharger artwork.
- Azure Key Vault signing and verification for the connector and MSI, with GitHub OIDC and non-exportable signing keys.
- All nine inherited Power Query regression queries, plus value assertions, joins, extended types, views, quoted identifiers and catalog isolation; native ADBC authentication, TLS and SQL dialect tests; installer install/repair/removal checks.

### Changed
- Follow Microsoft's documented `Adbc.Connection` / `SqlView.Generator` ADBC architecture and explicit driver metadata/type information.
- Pin Power Query SDK Tools 2.160.2, WiX 5.0.2 (the last release before OSMF terms), AzureSignTool 7.0.1, .NET 10 and current stable Azure signing SDKs. Verify downloaded SDK, server and native-driver SHA256 digests.
- Include TLS choice in the credential scope and reject invalid hosts/ports. Query folding identity excludes credentials and distinguishes TLS trust settings and catalogs.
- Give the MSI permanent Hardcharger-specific upgrade/component identities, preserving side-by-side GizmoSQL installations. Append connector trust without replacing unrelated certificate entries. Install the native driver in the Power Query host’s ADBC Drivers directory; the current engine does not use PATH for discovery.
- Retain upstream SQL dialect smoke coverage; replace the historical ODBC SQLTables diagnostic with native ADBC catalog tests.

### Fixed
- Initialize the installer verification log directory in isolated signing jobs so signed releases complete the same installation checks as development builds.
