# Trishanku – Protocol-Based Verification Orchestration Library

## 1. Purpose

Trishanku is an internal Python library that provides:

* Structured test execution orchestration
* Standardized directory lifecycle management
* Standardized report generation
* Aggregated state mapping
* Pluggable verification integration

It does NOT:

* Implement domain-specific verification logic
* Implement AI grading logic
* Enforce thresholds
* Define business rules

All verification logic is owned by client repositories.

Trishanku acts as a **verification infrastructure layer**.

---

# 2. Design Philosophy

### 2.1 Architectural Goals

1. Eliminate repetitive boilerplate across projects
2. Enforce structured artifact management
3. Provide standardized reporting format
4. Allow complete component override
5. Remain domain-agnostic
6. Remain stable long-term

---

### 2.2 Non-Goals

* Not a testing framework
* Not a pytest replacement
* Not an AI evaluator
* Not a CI tool
* Not a metrics engine

---

# 3. High-Level Architecture

Trishanku is composed of:

```
Protocols (Contracts)
        ↓
Default Implementations
        ↓
Orchestrator (Composition-based)
        ↓
Client-defined Verifiers
```

It uses **Protocol-based design** (PEP 544) instead of inheritance.

---

# 4. Core Components

There are four primary abstractions:

1. DirectoryManagerProtocol
2. TestCaseVerifierProtocol
3. ReportGeneratorProtocol
4. OrchestratorProtocol

Each has:

* A protocol definition
* A default implementation (optional except verifier)

---

# 5. Core Data Model

## 5.1 VerificationResult

This is the only object that must be returned by client verifiers.

```python
from dataclasses import dataclass, field
from typing import Dict, Any, Optional


@dataclass
class VerificationResult:
    passed: bool
    message: str

    score: Optional[float] = None
    threshold: Optional[float] = None

    metrics: Dict[str, Any] = field(default_factory=dict)
    artifacts: Dict[str, str] = field(default_factory=dict)

    metadata: Dict[str, Any] = field(default_factory=dict)
```

### Required Fields

* `passed`
* `message`

### Optional Fields

* `score`
* `threshold`
* `metrics`
* `artifacts`
* `metadata`

The orchestrator does not interpret these fields.
It only serializes them.

---

# 6. Protocol Definitions

---

## 6.1 DirectoryManagerProtocol

Responsible for managing filesystem structure.

```python
from typing import Protocol
from pathlib import Path


class DirectoryManagerProtocol(Protocol):

    def setup_module(self, module_name: str) -> Path:
        ...

    def setup_test_case(self, module_name: str, test_case_name: str) -> Path:
        ...

    def get_input_path(self, module_name: str, test_case_name: str) -> Path:
        ...

    def get_actual_path(self, module_name: str, test_case_name: str) -> Path:
        ...

    def get_expected_path(self, module_name: str, test_case_name: str) -> Path:
        ...
```

---

## 6.2 TestCaseVerifierProtocol

Defined but not implemented.

Client must implement this.

```python
from typing import Protocol
from pathlib import Path


class TestCaseVerifierProtocol(Protocol):

    def verify(
        self,
        actual_path: Path,
        expected_path: Path
    ) -> VerificationResult:
        ...
```

---

## 6.3 ReportGeneratorProtocol

Responsible for writing reports and aggregations.

```python
from typing import Protocol
from pathlib import Path


class ReportGeneratorProtocol(Protocol):

    def write_test_case_report(
        self,
        result: VerificationResult,
        test_case_path: Path
    ) -> None:
        ...

    def write_module_report(self, module_path: Path) -> None:
        ...

    def write_final_report(self, root_path: Path) -> None:
        ...
```

---

## 6.4 OrchestratorProtocol

High-level coordination.

```python
from typing import Protocol


class OrchestratorProtocol(Protocol):

    def start_test(self, test_case_name: str) -> None:
        ...

    def verify(self, verifier: TestCaseVerifierProtocol) -> None:
        ...

    def end_test(self) -> None:
        ...
```

---

# 7. Default Implementations

Default implementations are optional components.

Clients may:

* Use all defaults
* Replace one
* Replace all

---

## 7.1 Default Directory Layout

```
.trishanku/
├── <module_name>/
│   ├── <test_case_name>/
│   │   ├── input/
│   │   ├── actual/
│   │   ├── expected/
│   │   └── report.json
│   └── module_report.json
└── final_report.json
```

---

## 7.2 DefaultDirectoryManager

Responsibilities:

* Create root `.trishanku`
* Create module folder
* Create test case folder
* Ensure `input/actual/expected`
* Return correct paths

Must be:

* Idempotent
* Safe for repeated runs
* Deterministic

---

## 7.3 DefaultReportGenerator

Responsibilities:

### Test Case Level

Create `report.json`:

```json
{
  "schema_version": "1.0",
  "module": "ai_logic",
  "test_case": "summary_generation",
  "status": "PASS",
  "score": 0.91,
  "threshold": 0.85,
  "message": "Semantic similarity acceptable",
  "metrics": {},
  "artifacts": {},
  "metadata": {},
  "timestamp": "ISO8601"
}
```

---

### Module Level

Aggregate:

```json
{
  "total_tests": 10,
  "passed": 9,
  "failed": 1,
  "pass_rate": 0.9
}
```

---

### Project Level

Aggregate all modules into:

```json
{
  "modules": {...},
  "overall_pass_rate": 0.92,
  "overall_status": "HEALTHY"
}
```

---

# 8. Default Orchestrator Implementation

The orchestrator composes components.

```python
class DefaultTrishankuRunner:

    def __init__(
        self,
        module: str,
        directory_manager: DirectoryManagerProtocol,
        report_generator: ReportGeneratorProtocol
    ):
        self.module = module
        self.directory_manager = directory_manager
        self.report_generator = report_generator
```

### Execution Flow

1. setup_module()
2. start_test()
3. execute client logic
4. verify()
5. write report
6. end_test()
7. generate module report
8. generate final report

No domain logic is embedded.

---

# 9. Client Usage Example

### Folder Verification Example

```python
class FolderVerifier:

    def verify(self, actual_path, expected_path):
        # custom directory diff logic
        ...
        return VerificationResult(
            passed=True,
            message="All files match"
        )
```

Usage:

```python
with DefaultTrishankuRunner(module="doc_generation") as tr:
    tr.start_test("create_invoice")

    generate_invoice()

    tr.verify(FolderVerifier())

    tr.end_test()
```

---

### AI Verification Example

```python
class SemanticVerifier:

    def verify(self, actual_path, expected_path):
        score = compute_cosine_similarity(...)
        return VerificationResult(
            passed=score > 0.85,
            score=score,
            threshold=0.85,
            message="Semantic evaluation"
        )
```

Library does not interpret score.

---

# 10. Extension Model

Clients may override:

| Component        | Use Case                  |
| ---------------- | ------------------------- |
| DirectoryManager | Cloud storage, temp dirs  |
| ReportGenerator  | DB logging, custom schema |
| Orchestrator     | Async execution           |
| Verifier         | Domain-specific logic     |

---

# 11. Stability Guidelines

To maintain cross-project consistency:

1. Do not frequently change report schema
2. Version schema (`schema_version`)
3. Keep protocols minimal
4. Avoid adding domain fields to core models
5. Keep orchestrator thin

---

# 12. AI Copilot Implementation Notes

For AI copilots implementing this:

* Implement protocols exactly as defined
* Use composition, not inheritance
* Do not embed domain logic in orchestrator
* Ensure directory creation is idempotent
* Ensure report writing is atomic
* Serialize using JSON with stable keys
* Always record timestamps in ISO8601

---

# 13. Design Summary

Trishanku is:

* A verification orchestration scaffold
* Protocol-based
* Composable
* Domain-neutral
* Internally extensible
* Boilerplate-eliminating

It is not:

* A testing framework
* An AI grader
* A metrics engine

---
