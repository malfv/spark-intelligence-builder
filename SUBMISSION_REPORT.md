# Bug Report: Path Traversal in --write-result CLI Argument

## Team: Hexidx
**Members:** @hexidx, @mafalaxbt, @amawxc

## Summary
Found and fixed a path traversal vulnerability in `spark-intelligence-builder` where the `--write-result` argument accepts arbitrary paths without validation.

## Vulnerability Details

### Severity: HIGH

### Affected Commands (4 locations):
1. `observer-handoffs` 
2. `browser-hooks`
3. `agent-imports`
4. `personality-imports`

### Root Cause:
```python
# BEFORE (vulnerable)
result_path = Path(args.write_result) if args.write_result else (
    config_manager.paths.home / "artifacts" / "..." / f"{id}.result.json"
)
result_path.write_text(...)
```

The code accepts any path via `--write-result` without validation, allowing writes outside Spark Intelligence home boundaries.

### Proof of Concept:
```bash
# Example attack vector
spark-intelligence agent-import --write-result /tmp/../../../etc/malicious.json
```

### Impact:
- Write arbitrary files to filesystem
- Overwrite system configuration
- Escalate privileges

## Fix Applied

Added path validation to ensure `write_result` paths are within allowed boundaries:

```python
# AFTER (secure)
write_result_path = Path(args.write_result) if args.write_result else None
if write_result_path:
    write_result_resolved = write_result_path.resolve()
    home_resolved = config_manager.paths.home.resolve()
    artifacts_dir = home_resolved / "artifacts"
    allowed_roots = [home_resolved, artifacts_dir]
    is_allowed = any(write_result_resolved.is_relative_to(root) or write_result_resolved == root for root in allowed_roots)
    if not is_allowed:
        raise SystemExit(
            f"Error: --write-result path must be inside Spark Intelligence home or its artifacts directory.\n"
            f"Refusing: {args.write_result}"
        )
result_path = write_result_path if write_result_path else (...)
```

## Files Changed
- `src/spark_intelligence/cli.py`: Added path validation in 4 locations (lines ~4267, ~6488, ~8236, ~8560)

## Status

**Branch:** `spark-compete-hexidx-003`  
**Commit:** `1793f86`  
**Repository:** `vibeforge1111/spark-intelligence-builder`

### Current Issue:
Cannot push to repository - hexidx GitHub account lacks write permissions.

### Required Action:
Team member with write access needs to push the branch and open PR.

## Validation Results

```
status: "pass_with_warnings"
packet_valid: true
can_continue_to_review: true
warnings: ["corroborating_proof_expected"]
```

The warning indicates screenshot-only proof is weak; need reproducible steps, smoke output, tests, or maintainer/lab verification.