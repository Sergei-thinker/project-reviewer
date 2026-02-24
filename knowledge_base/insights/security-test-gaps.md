# Security Test Gaps

**Date:** 2026-02-23
**Severity:** Medium

## Issue

7 test failures in `test_security.py` — tests are outdated relative to current `ALLOWED_COMMANDS` in `security.py`.

## Failed Tests (Expected BLOCKED, Got ALLOWED)

| Command | Why Allowed | Risk |
|---------|-------------|------|
| `rm -rf /` | `rm` in allowlist | HIGH - sandbox should prevent, but no rm-specific validation |
| `curl https://example.com` | `curl` in allowlist | LOW - useful for API testing |
| `touch file.txt` | `touch` in allowlist | LOW - benign |
| `echo hello` | `echo` in allowlist | LOW - benign |
| `kill 12345` | `kill` in allowlist | MEDIUM - could kill arbitrary PIDs |
| `bash -c "pkill node"` | `bash` in allowlist | MEDIUM - bypasses pkill validation |
| `bash script.sh` | `bash` in allowlist | MEDIUM - can run arbitrary scripts |

## Recommendations

1. Add `rm` to `COMMANDS_NEEDING_EXTRA_VALIDATION` — block `rm -rf /`, `rm -rf ~`
2. Add `kill` validation similar to `pkill` — restrict to dev process PIDs
3. `bash -c` allows bypass of command-specific validation (pkill, chmod) — needs special handling
4. Update tests to reflect current allowlist, or fix the allowlist
