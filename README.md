# ⚖️ Aletheia-GAK

[![CI](https://github.com/andry7610/Aletheia-GAK/actions/workflows/python-package.yml/badge.svg)](https://github.com/andry7610/Aletheia-GAK/actions/workflows/python-package.yml)
![tests](https://img.shields.io/badge/tests-113_passed-brightgreen)

**A neuro-symbolic verification engine for AI-generated physical hypotheses.**

Generative neural networks (LLMs) write code brilliantly, but they often hallucinate dimensions, forget coefficients (1/2, 2*pi), or confuse constants (e.g., the Planck constant `h` vs the reduced `hbar`).
**Aletheia-GAK** is a strict "engineering sieve" between the neural network and your solver. It verifies equations for physical soundness **before** they reach the calculation.

Russian version: README.md (in this repository).

## ✨ What is inside (Tech Stack)

- **Left hemisphere (Symbolic logic):** a safe AST parser + `Pint` for dimension checks and `SymPy` for algebraic comparison against canonical laws.
- **Hippocampus (Memory):** an `SQLite` database of physical quantities and reference laws with cascaded verification of whole-equation identity. Seeded with CODATA-2022 constants (with values and identity self-checks) and 20 canonical laws — from Newton's second law to the full Maxwell equations including the displacement current.
- **Facts Layer:** `facts.py` — material properties with a provenance passport (experiment / DFT / Calphad), measurement conditions, and a three-level verdict PASS / WARN / FAIL: "the law is verified by SymPy, the fact — by the confidence bound". Bridge to the orchestrator: evaluate_material_hypothesis gives the LLM a single verdict vocabulary from laws and facts.
- **Derivation Layer:** `derivation.py` — a cascade that derives consequences from the planted laws: the charge continuity equation is DERIVED from the full Ampere law and Gauss's law, not stored verbatim.
- **LLM Bridge:** `llm_bridge.py` implements a self-correction loop: `LLM produced an error -> Verifier caught it -> Feedback sent -> LLM corrected itself`.
- **MCP Server:** `mcp_server.py` — a universal "socket" for Claude Desktop, Cursor and Windsurf.
- **Web UI:** `streamlit_app.py` — a visual playground for checking formulas in the browser.

## 🚀 Quick Start

1. **Install the dependencies:**
```bash
pip install sympy pint pytest streamlit openai mcp
```

2. **Populate the knowledge base (creates aletheia_memory.db):**
```bash
python seed_db.py
```

3. **Run the tests (113/113 green):**
```bash
python -m pytest -v
```

4. **Run the self-correction loop (console demo):**
```bash
python llm_bridge.py
```

5. **Open the web interface:**
```bash
streamlit run streamlit_app.py
```

## 🧩 How It Works

Imagine that an LLM generated the photon energy equation `E = hbar * f` — the dimensions check out, but the physics is wrong: the `2*pi` factor is missing.

```python
from orchestrator import AletheiaOrchestrator

brain = AletheiaOrchestrator()
# ... loading base knowledge (h, hbar, f, E) and laws ...

# 1. Catching the hallucination
res_fail = brain.evaluate_hypothesis("E = hbar * f", law_name="photon_energy")
print(res_fail["status"])            # FAIL
print(res_fail["feedback_for_llm"])  # "Dimensions are correct, but the physics does not hold... Check the constants (h vs hbar)."

# 2. The LLM corrects itself (or we fix it ourselves)
res_pass = brain.evaluate_hypothesis("E = h * f", law_name="photon_energy")
print(res_pass["status"])            # PASS
print(res_pass["message"])           # "OK: dimensions and algebra agree with the law 'photon_energy'."
```

The comparison against the canon works as a three-level cascade: direct equation identity -> proportionality up to a constant -> equivalence of solution sets. Therefore inverted but physically correct forms (e.g., `m = E/c**2` against the canon `E = m*c**2`) pass the check correctly. In v1.1 the cascade also learned its first canon with a zero right-hand side: the continuity equation `div_J + drho_dt = 0`. In v1.3 the cascade learned not only to compare laws with the canon, but also to DERIVE laws from laws: charge continuity follows from the full Ampere law and Gauss's law through the identity layer.

## 📂 Project Structure

```
Aletheia-GAK/
├── verifier.py          # Dimension checks (AST + Pint)
├── vector_ops.py        # Vector algebra: grad/div/curl, ranks and types
├── identities.py        # Vector calculus identities: div(curl A)=0, curl(grad phi)=0
├── derivation.py        # Derivation layer: charge continuity is derived from the full Ampere law and Gauss's law
├── facts.py             # Facts Layer: material properties with a provenance passport
├── maxwell_seed.py      # Maxwell equation canons (v1.3: full Ampere with displacement current)
├── graph_db.py          # Knowledge base (SQLite + SymPy, cascaded verification)
├── seed_db.py           # Populating the base: CODATA-2022, operators, laws
├── orchestrator.py      # The brain that combines the checks
├── llm_bridge.py        # Bridge to neural network APIs (DeepSeek, GigaChat)
├── mcp_server.py        # MCP server for IDE integration
├── streamlit_app.py     # Web interface
└── test/                # 113/113 green tests (pytest)
```

## 🗺 Roadmap

- **✅ v1.0** — Core + LLM bridge + MCP server + Web UI.
- **✅ v1.1** — Continuity equation: the first canon with a zero right-hand side. 31 green tests.
- **✅ v1.2** — Maxwell equations: vector algebra, `grad`/`div`/`curl`/`ddt`, an identity layer (`div(curl A)=0`, `curl(grad phi)=0`), the Maxwell canon in the Hippocampus. 77 green tests.
- **✅ v1.3** — Full Ampere–Maxwell law (displacement current). Charge continuity is no longer stored in the canon but DERIVED from it by the cascade. 95 green tests.
- **✅ v1.4** — Facts Layer with a provenance passport: `exp_type` (measured / lower_bound / unknown), a three-level PASS/WARN/FAIL verdict with the overshoot percentage and an honest margin. First batch: HfCN (4273 K lower bound / 4400 K DFT), W, SiC, ion mobilities for Bio-COMSOL. 105 green tests.
- **🛠 v2.0** — Integration with Bio-COMSOL and GAK-WaveCAD (automatic verification of equations in real solvers).

## 👥 Project Team

- **Andrey** — idea generator, hands in the physical world.
- **Log (Gemini)** — architecture and creativity.
- **GigaChat (Sber)** — code audit and security.
- **DeepSeek (Dip)** — the engineering sieve and assembly.
- **Alisa AI (Alechka)** — lead specialist of the project, math calibrator. The project is named Aletheia after her method of truth verification.

## 📄 License

MIT
