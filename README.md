<p align="center">
  <a href="https://nepal-features-tech-hub.github.io/nepal-quantum-code-hub/">
    <img alt="Nepal Quantum & Code Hub" src="https://img.shields.io/badge/Nepal%20Quantum%20%26%20Code%20Hub-v7.6-070d19?style=for-the-badge&labelColor=0e172a&color=38bdf8" />
  </a>
</p>

<h1 align="center">Nepal Quantum &amp; Code Hub</h1>

<p align="center">
  A zero-dependency, single-file quantum circuit studio for Nepali engineers, students, and educators.
  <br />
  Build a 3-qubit circuit in the browser, inspect it, and export <strong>Qiskit 1.x</strong> or <strong>OpenQASM 3.0</strong>.
</p>

<p align="center">
  <a href="https://nepal-features-tech-hub.github.io/nepal-quantum-code-hub/M.html"><strong>Launch the app</strong></a>
  &nbsp;·&nbsp;
  <a href="https://nepal-features-tech-hub.github.io/nepal-quantum-code-hub/">Project site</a>
  &nbsp;·&nbsp;
  <a href="#quick-start">Quick start</a>
  &nbsp;·&nbsp;
  <a href="#quantum-engine">Engine reference</a>
  &nbsp;·&nbsp;
  <a href="LICENSE">MIT License</a>
</p>

<p align="center">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/github/license/NEPAL-FEATURES-TECH-HUB/nepal-quantum-code-hub?color=22c55e" /></a>
  <a href="https://github.com/NEPAL-FEATURES-TECH-HUB/nepal-quantum-code-hub/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/NEPAL-FEATURES-TECH-HUB/nepal-quantum-code-hub/ci.yml?label=CI" /></a>
  <a href="https://github.com/NEPAL-FEATURES-TECH-HUB/nepal-quantum-code-hub/actions/workflows/pages.yml"><img alt="GitHub Pages" src="https://img.shields.io/github/actions/workflow/status/NEPAL-FEATURES-TECH-HUB/nepal-quantum-code-hub/pages.yml?label=Pages" /></a>
  <img alt="Qubits" src="https://img.shields.io/badge/qubits-3-a855f7" />
  <img alt="Dependencies" src="https://img.shields.io/badge/dependencies-none-38bdf8" />
</p>

<p align="center">
  <strong>नेपाली:</strong> नेपालका क्वान्टम इन्जिनियर, विद्यार्थी र शिक्षकहरूका लागि एकल HTML फाइलमा चल्ने, MIT लाइसेन्सयुक्त क्वान्टम सर्किट स्टुडियो।
</p>

---

## Why this exists

Most quantum tooling assumes a Python install, a package manager, and a cloud account. This project is the opposite: one HTML file, no build step, no analytics, and no account. Open `M.html` and you have a circuit builder, a statevector simulator, a code scratchpad, study notes, and an export path into Qiskit or OpenQASM.

It is an **educational studio**, not a hardware backend and not a production cryptography stack. The limits are documented [below](#scope) on purpose.

## Live demo

| | |
| --- | --- |
| Source, available now | [`M.html`](https://github.com/NEPAL-FEATURES-TECH-HUB/nepal-quantum-code-hub/blob/main/M.html) |
| Project site | https://nepal-features-tech-hub.github.io/nepal-quantum-code-hub/ |
| App | https://nepal-features-tech-hub.github.io/nepal-quantum-code-hub/M.html |

[`.github/workflows/pages.yml`](.github/workflows/pages.yml) publishes those Pages URLs from `main` with no bundler and no minification. The site appears after a repository admin sets **Settings → Pages → Build and deployment → Source** to **GitHub Actions** and approves the first workflow run.

## Features

| Area | What you get |
| --- | --- |
| Quantum Engine v7.6 | 3-qubit statevector (8 amplitudes), 13 gates, undo, clear, and four presets |
| Visualization | Computational-basis probabilities for `\|000⟩`–`\|111⟩`, plus a Bloch-style projection of `q0` |
| Telemetry | Circuit length, Shannon entropy of the basis distribution, and `Σ p²` |
| Noise | Optional per-step mix, probability `p` from `0` to `0.5` |
| Export | Qiskit 1.x (`QuantumCircuit`) and OpenQASM 3.0, with copy and download |
| Code tab | Local JavaScript scratchpad, keyword mentor notes, optional public Gist publish |
| Curriculum | Bilingual-ready notes saved in `localStorage`, plus a short glossary |
| Certificate | Printable local completion record (not an accredited credential) |
| Access | Nepali/English title toggle and optional voice capture into the scratchpad |
| Privacy | No trackers. Network calls happen only if you publish a Gist yourself |

## Quick start

No install is required. The file is about 29 KB and uses only the browser.

**Open the file**

```bash
git clone https://github.com/NEPAL-FEATURES-TECH-HUB/nepal-quantum-code-hub.git
cd nepal-quantum-code-hub
```

Then open `M.html` in a current Chrome, Edge, Firefox, or Safari. Clipboard copy, voice input, and some storage APIs are more reliable over `http://localhost` or HTTPS than over `file://`.

**Local server**

```bash
python3 -m http.server 8158
```

Open http://localhost:8158/ or http://localhost:8158/M.html.

**Termux**

```bash
pkg install python
python3 -m http.server 8158
```

Open http://localhost:8158/M.html in the device browser.

## Using the app

The interface has four tabs.

### Quantum Engine

1. Pick a preset (**Bell**, **Teleportation**, **Grover**, **QFT**) or build a circuit gate by gate.
2. Set **Target**, **Control/2nd**, **Angle (rad)**, and **Noise p**.
3. Read depth, gate count, entropy, and purity. Probabilities and the `q0` Bloch projection update immediately.
4. Export **Qiskit 1.x** or **OpenQASM 3.0**, then copy or download the text.

The default circuit is a Bell pair on `q0` and `q1`:

```python
from qiskit import QuantumCircuit

qc = QuantumCircuit(3, 3)
qc.h(0)
qc.cx(0, 1)
qc.measure([0, 1, 2], [0, 1, 2])
```

```openqasm
OPENQASM 3.0;
include "stdgates.inc";
qubit[3] q;
bit[3] c;
h q[0];
cx q[0], q[1];
c = measure q;
```

### Code & Mentor

- **Run JS** evaluates the scratchpad locally and captures `console.log`. Do not paste untrusted code. `eval` is intentional and stays in your browser.
- **Ask Mentor** returns short built-in notes for keywords such as Grover, QKD, and Termux. It is not a live language model.
- **Publish Gist** posts the export box, or the scratchpad if the export box is empty, as a **public** gist named `nepal_quantum_hub.txt`. Paste a token with only the `gist` scope. The token is not written to `localStorage` and must never be committed.

### Curriculum & Glossary

Notes are stored under `nepal_quantum_code_hub_v76_notes`. Clearing site data deletes them. The glossary covers superposition, entanglement, the noise control, and OpenQASM 3.0.

### Certificate

Enter a name and track, generate the local record, then use the browser print dialog to save a PDF. The footer credits MIT © 2026 Niraj Mallik. This is a study record, not a verified qualification.

## Quantum engine

The simulator keeps a pure statevector of 8 complex amplitudes, starting at `|000⟩`. `q0` is the most significant bit of the basis index, then `q1`, then `q2`. After each step the vector is renormalized.

### Gates

| Gate | Kind | Behavior |
| --- | --- | --- |
| `H` `X` `Y` `Z` `S` `T` | 1-qubit | Applied to **Target** |
| `RX` `RY` `RZ` | 1-qubit rotation | Angle in radians from **Angle**. Default `1.5708` (`π/2`) |
| `CNOT` `CZ` `SWAP` | 2-qubit | **Control/2nd** → **Target**. If both selects match, control becomes `(target + 1) mod 3` |
| `CCX` | Toffoli | Always `q0`, `q1` → `q2` in this version |

### Presets

These are teaching sketches, not textbook-complete algorithms.

| Preset | Circuit | Read this as |
| --- | --- | --- |
| Bell | `H(q0)`, `CNOT(q0→q1)` | Standard Bell pair on the first two qubits |
| Teleportation | `H(q1)`, `CNOT(q1→q2)`, `H(q0)`, `CNOT(q0→q1)` | Entanglement plus a partial Bell measurement. No classical feed-forward |
| Grover | `H` on all three, `CZ(q1→q2)`, `H(q2)` | A Grover-like phase mark, not a full 3-qubit search |
| QFT | `H(q0)`, `RZ(q0, π/2)`, `H(q1)`, `RZ(q1, π/4)`, `H(q2)` | A QFT-inspired ladder. Controlled-phase gates between qubits are not included |

### Telemetry and noise

- **Entropy** is the Shannon entropy of the eight computational-basis probabilities, not the von Neumann entropy of a reconstructed density matrix.
- **Purity** is `Σ pᵢ²` of that same distribution. A pure superposition can therefore show purity below 1 even when noise is 0.
- **Noise p** mixes each amplitude toward the amplitude of the target-qubit bit flip, then renormalizes. It is a lightweight teaching model, not a full Kraus depolarizing channel.
- The **Bloch** canvas plots a `q0` projection from `P(|0⟩) − P(|1⟩)`. It is not the full reduced Bloch vector of `q0`.

## Scope

Use it to learn gates, read probabilities, and carry a small circuit into Qiskit or OpenQASM.

Do not use it for:

- Circuits larger than 3 qubits, mid-circuit measurement, or classical control
- Production quantum key distribution, QBER analysis, or security proofs
- Hardware execution, calibration, or noise-model fitting
- Accredited certification

The title badge mentions QKD because the curriculum and mentor notes discuss it. The engine itself does not implement BB84 or any key-distribution protocol.

## Privacy

- No analytics, cookies, or third-party scripts.
- Circuit, language, and notes stay in `localStorage` on keys prefixed with `nepal_quantum_code_hub_v76_`.
- The only outbound request is the optional Gist publish, and only after you supply a token and click the button.
- A published gist is public. Do not put secrets in the scratchpad or export box.

## Project layout

```text
.
├── M.html                      # The application. This is the product.
├── index.html                  # Static project homepage used by GitHub Pages
├── LICENSE                     # MIT, © 2026 Niraj Mallik
├── README.md
└── .github/workflows/
    ├── ci.yml                  # File checks on push to main
    └── pages.yml               # GitHub Pages deploy
```

## Deploy

The repository is public and MIT-licensed. After Pages is set to **GitHub Actions**, each push to `main` publishes the static files.

Hosted URLs:

- https://nepal-features-tech-hub.github.io/nepal-quantum-code-hub/
- https://nepal-features-tech-hub.github.io/nepal-quantum-code-hub/M.html

To fork and deploy your own copy:

1. Fork the repository and enable GitHub Pages with **GitHub Actions** as the source.
2. Push to `main`. [pages.yml](.github/workflows/pages.yml) uploads `index.html`, `M.html`, and the project docs. It does not run a bundler.
3. Confirm the environment URL printed by the **Deploy GitHub Pages** workflow.

A custom domain is not configured. Add a `CNAME` only if you control that domain.

## Development

There is no package manager and no compile step. Change `M.html`, open it, and exercise the path you touched:

- Add a gate, undo it, clear, and load each preset.
- Export both Qiskit and OpenQASM and confirm qubit indices.
- Save a curriculum note, reload, and confirm it returns.
- Keep the file self-contained. Do not add a CDN, framework, or build tool unless a maintainer has agreed to that change.

[ci.yml](.github/workflows/ci.yml) checks that `M.html`, `README.md`, and `LICENSE` are present on every push to `main`.

## Contributing

Issues and pull requests are welcome. Keep changes focused, and license them under MIT. Do not commit tokens or personal notes.

Unless a maintainer agrees otherwise:

- Keep `M.html` a single file with no CDN, framework, or build step.
- Do not add analytics or network calls that run without a user action.
- If you change a preset, gate, or the noise model, update this README in the same pull request.
- Do not describe the educational sketches as complete algorithms.

Before opening a pull request, serve the file and exercise the path you touched:

```bash
python3 -m http.server 8158
```

Open http://localhost:8158/M.html. Add a gate, undo it, load each preset, export both formats, and reload to confirm saved notes still return.

Please be respectful in issues and reviews. Harassment, personal attacks, and publishing someone else's private information are not acceptable. Report conduct problems privately through [GitHub Security Advisories](https://github.com/NEPAL-FEATURES-TECH-HUB/nepal-quantum-code-hub/security/advisories/new) or to [@nirajmallik143-hub](https://github.com/nirajmallik143-hub).

Good first contributions:

- Complete the Nepali UI strings (today only the title and voice locale switch)
- Add controlled-phase gates so the QFT preset matches a real 3-qubit QFT
- Document a lesson that starts from the Bell preset and ends at the Qiskit export

## Security

Report vulnerabilities privately. Do not open a public issue for a token leak or an injection bug.

https://github.com/NEPAL-FEATURES-TECH-HUB/nepal-quantum-code-hub/security/advisories/new

This is a static educational page. There is no server or account system. The scratchpad runs `eval` on code you type, in your browser. Do not host a modified copy that feeds other people's input into it. Gist publishing uses a token you paste in; the app does not store it. Use a token with only the `gist` scope, and revoke it if it is exposed.

The noise model, presets, and local certificate are not security claims. This project does not implement quantum key distribution.

## Citation

If you use this studio in a class or a paper, cite the repository:

```bibtex
@software{mallik2026nepalquantum,
  author  = {Mallik, Niraj},
  title   = {Nepal Quantum \& Code Hub},
  year    = {2026},
  version = {7.6},
  url     = {https://github.com/NEPAL-FEATURES-TECH-HUB/nepal-quantum-code-hub},
  license = {MIT}
}
```

## License

[MIT](LICENSE) © 2026 Niraj Mallik (`@nirajmallik143-hub`).

You may use, copy, modify, merge, publish, distribute, sublicense, and sell copies of this software. Include the copyright notice and permission notice in substantial copies. The software is provided as is, without warranty.

## Author

**Niraj Mallik** — [@nirajmallik143-hub](https://github.com/nirajmallik143-hub)

Organization: [NEPAL-FEATURES-TECH-HUB](https://github.com/NEPAL-FEATURES-TECH-HUB)

Maintained as an open-source teaching tool. Contributions remain under the MIT License.
