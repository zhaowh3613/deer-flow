# Testing Guide

## Running Tests

From the `backend/` directory:

```bash
# Run all tests
make test

# Run a specific test file
PYTHONPATH=. uv run pytest tests/test_<feature>.py -v

# Run with verbose output
PYTHONPATH=. uv run pytest tests/ -v
```

## Test Organization

Tests live in `backend/tests/` and follow the naming convention `test_<feature>.py`.

### Key Test Files

| Test File | Coverage |
|-----------|----------|
| `test_client.py` | Embedded client (77 tests including Gateway conformance) |
| `test_client_live.py` | Live integration tests (requires `config.yaml`) |
| `test_memory_updater.py` | Memory system updater |
| `test_harness_boundary.py` | Harness → App import boundary enforcement |
| `test_docker_sandbox_mode_detection.py` | Docker/provisioner mode detection |
| `test_provisioner_kubeconfig.py` | Kubeconfig file/directory handling |

### Boundary Test

`test_harness_boundary.py` enforces the dependency rule that the harness package (`packages/harness/deerflow/`) never imports from the app layer (`app.*`). This runs in CI for every pull request.

### Gateway Conformance Tests

`TestGatewayConformance` in `test_client.py` validates that embedded client methods return data conforming to Gateway API Pydantic response models. If the Gateway adds a required field that the client doesn't provide, `ValidationError` is raised and CI catches the drift.

Covered models: `ModelsListResponse`, `ModelResponse`, `SkillsListResponse`, `SkillResponse`, `SkillInstallResponse`, `McpConfigResponse`, `UploadResponse`, `MemoryConfigResponse`, `MemoryStatusResponse`.

## Writing Tests

### Guidelines

- Every new feature or bug fix must be accompanied by unit tests
- Prefer pure unit tests with no external dependencies for config/utility modules
- If a module causes circular import issues, add a `sys.modules` mock in `tests/conftest.py` (see existing example for `deerflow.subagents.executor`)
- Tests must pass before a feature is considered complete

### Example Test

```python
import pytest

def test_my_feature():
    """Test description."""
    result = my_function(input_data)
    assert result == expected_output

def test_edge_case():
    """Test edge case handling."""
    with pytest.raises(ValueError):
        my_function(invalid_input)
```

## CI Integration

Backend tests run via GitHub Actions for every pull request:

- Workflow: `.github/workflows/backend-unit-tests.yml`
- Includes boundary tests, sandbox mode detection, and kubeconfig handling
- All tests must pass for PR to be mergeable

## Code Quality

```bash
# Lint
make lint

# Format
make format
```

Uses `ruff` with 240-character line length. Configuration in `backend/ruff.toml`.
