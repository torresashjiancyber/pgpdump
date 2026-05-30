# Pattern B Fix Summary - VC-53646

## Finding

**Repository:** venafi/pgpdump
**Finding ID:** SC-PGPDUMP-003
**Severity:** Medium
**CWE:** CWE-1104
**Issue:** Fork drift - venafi/pgpdump at v0.33 (2018); upstream kazu-yamamoto/pgpdump at v0.36+

## Remediation Applied

Rebased the venafi fork from v0.33 (2018) onto upstream v0.37 (latest stable release), preserving all venafi-specific patches.

### Changes

1. **Upstream updates (v0.33 → v0.37):**
   - Moved source files to `src/` directory
   - Migrated build system from Makefile.in to Automake (Makefile.am)
   - Renamed `data/` to `test/` directory
   - Added GitHub Actions CI/CD workflow
   - Fixed C23 compatibility issues
   - Fixed TAG_NUM macro out-of-bounds access
   - Updated test infrastructure
   - Multiple security and bug fixes from upstream

2. **Venafi-specific features preserved:**
   - SSH2 private key export functionality (`src/export.c`)
   - `-e` command-line option for exporting keys
   - Updated README with fork-specific documentation
   - PEM format export (instead of raw binary)
   - Support for exporting subkeys

### Files Modified

- Source files moved to `src/` directory structure
- New file: `src/export.c` (SSH2 export functionality)
- Updated: `Makefile.am` (Automake build configuration)
- Updated: `configure.ac` (replaces configure.in)
- Updated: README.md (fork documentation)
- Removed: Old build files (Makefile.in, configure, config.h.in)

### Build Status

Project uses Automake. Build requires `autoreconf -fvi` to generate configure script before building.

## Impact

This update brings the venafi fork up to date with 4+ years of upstream improvements while maintaining the fork's SSH2 export functionality. The fork is now based on v0.37, which includes important security fixes and compatibility updates.
