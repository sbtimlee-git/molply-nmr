# MolPly-NMR — Bruker 1D NMR Web Analytical Workbench

**[Live Web App (GitHub Pages)](https://sbtimlee-git.github.io/molply-nmr/)** · Supports **KR / EN** language toggle · **100% Client-Side Browser Processing** (your NMR data never leaves your computer)

MolPly-NMR is a zero-dependency, single-file interactive web workbench for visualizing, processing, and analyzing **Bruker TopSpin** 1D NMR datasets (`¹H`, `¹³C`, etc.) directly in the browser — from processed `1r/1i` spectra all the way down to raw time-domain `fid` Fourier Transform (`FID → FFT`).

---

## Key Features / 주요 기능

### Phase 1 — Zero-Dependency Bruker Parser & Ingestion
- **Drag & Drop `.zip` or Bruker Folder** anywhere on the window (native `DecompressionStream('deflate-raw')` ZIP parser, automatically skips nested backup `.zip` archives).
- **Complete Bruker TopSpin Support**: `1r`, `1i`, `fid`, `procs`, `acqus`, `title`, `intrng`, `integrals.txt`, `peaklist.xml`, `auditp.txt`.
- **Real-World Bruker Edge Cases Handled**:
  - Endianness (`BYTORDP`/`BYTORDA`), `int32` vs high-scan `float64` (`DTYPA = 2`), `2^NC_proc` true intensity scaling, and digital filter `DIGMOD`/`DSPFVS`/`GRPDLY` (`convdta` detection).

### Phase 2 — Interactive NMR Spectrum Viewer & Multi-Compare
- **High-DPI Canvas Renderer** with min/max pixel-column decimation (preserves sharp single-point peaks across 65k+ points at 60 FPS).
- **IUPAC NMR Conventions**: Reversed ppm X-axis (downfield → upfield), Overview minimap, **Mouse Wheel vertical Y-gain** (up to 5000× for weak `¹³C` signals), `Shift+Wheel` horizontal zoom, and 5 interaction modes (`Zoom`, `Pan`, `Peak`, `Integrate`, `Calibrate`).
- **Chemical Shift Calibration**: Click a solvent/reference peak to shift the entire ppm axis (`CD3CN`, `CDCl3`, `DMSO-d6`, `CD3OD`, `D2O`, `Acetone-d6`, `C6D6`, `THF-d8`, `TMS`).
- **Multi-Spectrum Comparison (`Stacked / Overlay`)**:
  - Visible-window, global max, or true `NC_proc` normalization.
  - **Per-spectrum X-axis fine alignment (`Δppm`)** + 1-click **Align all to Solvent Peak**.

### Phase 3 — Qualitative & Quantitative Analysis
- **Peak Picking**: Threshold-based auto-pick, click/drag manual picking, TopSpin `peaklist.xml` import, MAD noise σ & S/N estimation, and non-overlapping peak labels.
- **Integration, Auto-Integration & Molar Ratio Calculator**: 1-click **Auto-Integrate** (solvent/H₂O/TMS auto-exclusion, Lorentzian wing expansion, multiplet merging), drag-to-integrate, TopSpin `intrng`/`integrals.txt` import, stepped integral curves, reference proton normalization (`Set Ref`), and **Molar Ratio & Conversion %** calculator.
- **Multiplicity & J-Coupling Analyzer**: Computes `ΔHz` and identifies `s`, `d`, `t`, `q`, `dd`, `quint`, `sext`, `sept`, `m` from integral regions or selected peaks.
- **Solvent & Impurity Reference Guides**: Auto-detected solvent markers (`¹H` & `¹³C`) + common lab impurity overlay.
- **Export**: Publication-style NMR report copy (`¹H NMR (850 MHz, CD3CN) δ ...`), high-DPI PNG, and CSV tables.

### Phase 4 — Live Signal Processing Engine (100% Browser-Side)
- **Interactive 0th / 1st-Order Phase Correction (`ΔPHC0` / `ΔPHC1` + Pivot)** using `1r` + `1i` with **Auto Phase** (ACME entropy + negative-lobe minimization).
- **Baseline Correction**: **AsLS (Whittaker Smoother)** with O(N) banded pentadiagonal solver and **Iterative Sigma-Clipped Polynomial** (deg 1–5) with live orange preview curve.
- **Raw `fid` → FFT Reprocessing**: Time-domain FID preview (with `GRPDLY` marker), Exponential/Gaussian/Sine-Bell apodization (`LB`), Zero-Filling (`32K / 64K / 128K`), automatic Bruker digital filter `GRPDLY` compensation (auto-skipped for `convdta` / `DIGMOD=0`), Radix-2 Cooley-Tukey FFT, and 1-click **Restore TopSpin `1r`**.

---

## Usage

1. Open the **[Live Web App](https://sbtimlee-git.github.io/molply-nmr/)** (or open `index.html` locally in any modern browser).
2. Drag & drop your Bruker TopSpin `.zip` archive or experiment folder anywhere on the page.
3. Use `⚙️ Processing` to adjust phase, subtract baseline, inspect raw FID, or re-run FFT directly in your browser.

## License
MIT
