# AGENTS.md — lang-analyze

## Scope and status

lang-analyze is an independently installable Python library and CLI for text segmentation, lemmatization, normalization and adaptation of existing linguistic engines. It is a component of Glosset, but must also be useful without Anki. It does not own learner knowledge, databases of known words, flashcards, definitions, scheduling or GUI code.

When working in the Glosset checkout, consult the umbrella `AGENTS.md`, `ARCHITECTURE.md`, `ROADMAP.md` and relevant ADRs (two directories above this repository). When working independently, use this file and local documentation; report missing integration context rather than guessing. The design below is proposed until verified in code.

## Public contract

The initial proposed API is deliberately small:

```python
from dataclasses import dataclass
from typing import Protocol

@dataclass(frozen=True)
class Token:
    surface: str
    lemma: str
    start: int | None = None
    end: int | None = None

class Analyzer(Protocol):
    def analyze(self, text: str) -> list[Token]: ...
```

- Do not expose engine-specific objects in this contract or import Anki/AnkiMorphs types.
- Preserve token order and contextual lemmatization. Do not deduplicate tokens in the analysis API.
- When available, offsets are half-open Python string indices into the original input, not byte offsets or positions in normalized text. Document contractions, overlapping spans and unavailable offsets. Do not fabricate spans.
- Preserve original text and meaningful distinctions. Use Unicode NFC for canonical comparison where appropriate; do not globally strip accents, breathing marks or case. Document language-specific normalization and token filtering.
- Distinguish missing/failed analysis from valid empty results. Never silently guess a lemma, switch engines or discard unanalyzed lexical material as if successfully analyzed. Define error behavior during prototyping.
- Reuse initialized analyzers for batches, preserving input/result association. Exact batch signatures and error types remain open until tested.
- Keep detailed morphology, grammatical tutoring and dictionary lookup outside the initial API. Do not invent a grammatical annotation standard.

## Backend design

- Use a thin adapter around each engine. Configure the backend and model explicitly; keep language configuration separate from backend implementation.
- First investigate spaCy with Modern Greek and a compatible Ancient Greek model (greCy or OdyCy). Use the same spaCy adapter where practical. Add Stanza for Bulgarian at M4; other backends are demand-driven.
- Do not run multiple engines on each input by default. Compare alternatives in controlled experiments when accuracy warrants it.
- Keep heavyweight dependencies optional and load them only when requested. A missing model or dependency should yield an actionable error. Avoid implicit network downloads during analysis.
- Make model/backend versions and relevant normalization settings identifiable to consumers for reproducibility and cache invalidation. Do not introduce a persistent analysis cache unless needed.
- Verify code, model and corpus licenses separately. Do not bundle third-party models or corpora without checking redistribution rights.

## CLI and packaging

Proposed initial usage:

```sh
lang-analyze --lang grc --format json < text.txt
lang-analyze --lang el --format tsv < text.txt
lang-analyze --lang bg --format lemma < text.txt
```

- Share implementation between the Python API and CLI. Send machine-readable data to stdout, diagnostics to stderr, and return nonzero exit status on failure.
- Document output schemas, encoding and escaping. Keep output deterministic for the same input and configuration where the backend permits it.
- Use `pyproject.toml`, a `src/` layout and explicit optional dependencies. Establish supported Python versions based on actual backend compatibility, not guesses.
- Recommended initial tooling: pytest, Ruff and CI; select additional tooling only when useful. Keep normal unit tests independent of model downloads and heavyweight packages.
- Avoid network services, mandatory LLM dependencies, complex plugin frameworks and speculative abstractions. Persistent isolated workers may be introduced if integration experiments justify them.

## Verification

- Test API and CLI using a fake backend without external models. Include input ordering, empty input, failure behavior, Unicode normalization, combining marks, punctuation, offsets and contractions.
- Maintain separate, explicitly enabled real-model integration tests and manually checked linguistic fixtures. Include representative Modern Greek and authentic Ancient Greek prose first.
- Measure tokenization and lemma errors against verified expected results. Distinguish adapter errors from model errors. Never silently rewrite expected linguistic outputs to match a model.
- Use public-domain, appropriately licensed or original fixtures; record provenance. Do not redistribute proprietary dialogue or audio corpora.
- Report exact commands, model/library versions, pass/fail results and tests not run. Do not claim linguistic accuracy based solely on successful execution.

## Development workflow

- Inspect existing code and project configuration before changing them. Prefer small typed interfaces and focused patches.
- Add regression tests and update documentation when behavior changes. Discuss public API changes with the integration consumer and record significant decisions.
- Do not install dependencies, download models, commit, push or update superproject submodule pointers without authorization.
- Keep independent installation and operation working; do not assume the umbrella repository is present at runtime.

## Immediate task (M2)

Establish the standalone alpha: experiment with the Greek models, implement the minimal token API and spaCy backend, add CLI formats, fixtures, package metadata and tests. Do not implement all future backends, the reader or Anki integration in this milestone. Follow the current roadmap as the project progresses.
