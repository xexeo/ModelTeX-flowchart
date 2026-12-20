![ModelTeX-fluxogram](logo.svg)

# ModelTeX-fluxogram

**ISO 5807:1985 traditional flowcharts for LaTeX and TikZ**, built natively on the **OMG Diagram Definition 1.1** architecture of [`modeltex-base`](https://github.com/xexeo/ModelTeX-base/tree/omgdd) (branch `omgdd`).

- **Version:** `0.1.0` (`omgdd` branch)
- **Standard:** ISO 5807:1985 (all 23 Data, Process, and Special symbols + 3 Line symbols)
- **Author:** Geraldo Xexéo (Programa de Engenharia de Sistemas e Computação, COPPE, Universidade Federal do Rio de Janeiro)
- **Manual (PDF):** [`docs/manual.pdf`](docs/manual.pdf)
- **License:** LPPL 1.3c or later

## Highlights

- **All 23 ISO 5807 symbols:**
  - **Data (Clause 6):** `\FlowData`, `\FlowStoredData`, `\FlowDocument`, `\FlowMultiDocument`, `\FlowManualInput`, `\FlowDatabase` (`\FlowDirectAccess`), `\FlowSequentialStorage`, `\FlowInternalStorage`, `\FlowDisplay`, `\FlowCard`.
  - **Process (Clause 7):** `\FlowProcess`, `\FlowPredefined`, `\FlowManualOp`, `\FlowPreparation`, `\FlowDecision`, `\FlowLoopStart`, `\FlowLoopEnd`, `\FlowParallel`.
  - **Special (Clause 9):** `\FlowTerminator`, `\FlowConnector`, `\FlowOffPage`, `\FlowAnnotation`, `\FlowDelay`.
  - **Lines (Clause 8):** `\FlowLine`, `\FlowDashed`, `\FlowCommLink` (zigzag).
- **OMG DD 1.1 native:** forward references inside `\begin{fluxogram}[kind=program|system|data]`, semantic ports (`\FlowPort`), containment groups (`\FlowGroup`), `\ModelTeXModelElement` + `model=`, DC `bounds={x,y,w,h}`, DI `waypoints=`, scoped DG styles & markers, and immediate TikZ compatibility.
- **4-phase literate `.dtx`:** single source generating `modeltex-fluxogram.sty`, 4 live examples, and the 6-test executable suite `modeltex-fluxogram-tests.tex` verified on both pdfLaTeX and LuaLaTeX.

## Build and Test

```bash
latex modeltex-fluxogram.ins
pdflatex -halt-on-error modeltex-fluxogram-tests.tex
lualatex -halt-on-error modeltex-fluxogram-tests.tex
lualatex modeltex-fluxogram.dtx
```
