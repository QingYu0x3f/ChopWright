# ChopWright

**Round Seal Studio — craft the seal. Age the ink.**

A single-file, offline round company-seal designer that runs entirely in your browser.
No build step, no dependencies, no server, no network requests.

> 单文件、可离线运行的圆形公章设计工具：打开网页即可使用，支持圆弧排字、参考底图描摹、做旧印迹与高清透明 PNG 导出。

![ChopWright interface](screenshots/app-interface.png)

![Aged ink levels](screenshots/aged-ink-levels.png)

![Parameter extraction](screenshots/extract-modal.png)

![Sponsor dialog](screenshots/sponsor-modal.png)

## Features

- **Arc text** — the company name wraps symmetrically around the top arc. Adjust font, size, stroke weight, letter spacing, condensed width and gap to the outer ring, with live ink-height / arc-span / radius readouts and collision warnings.
- **Horizontal bottom text** — independent font, size, weight, tracking, width and X/Y position. Optional inner line (`印染加工` style) and bottom arc anti-counterfeit code.
- **Ring, star & ink** — outer-ring thickness, five-point star size and offset, ink colour presets and custom colour.
- **Seal diameter (v1.2)** — the outer diameter is adjustable between **38–45 mm** (42 mm by default); every metric, the reference overlay scale and the export DPI metadata follow the chosen diameter.
- **CAD-style reference overlay** — upload, drag in or paste a scan; drag to move, wheel to zoom, Shift-drag to rotate; auto-align to the red outer ring; guides and 2.5 mm grid; lock; never included in the exported PNG.
- **Parameter extraction (v1.2)** — with a reference image loaded, **从参考图提取参数** measures the scan and proposes ring width, star size/offset, arc-text metrics, bottom-text position/size and the arc-code radius/size in a review table; apply the rows you trust and fine-tune the rest.
- **Aged ink (v1.1)** — Light / Standard / Heavy presets plus five fine controls (intensity, mottling, grain, dropout, edge roughness) and a reseed button. Deterministic texture stays consistent between the live preview and the export.
- **Export** — 1024 / 2048 / 3072 / 4096 px square PNG, transparent or white background, DPI metadata for 42 mm output, editable filename, live preview and copy-to-clipboard.
- **Undo / redo (v1.2)** — up to 60 steps of parameter history (`Ctrl+Z` / `Ctrl+Y`), shared by the sliders, preset switches, extraction apply and config import.
- **Sponsor dialog (v1.3)** — a **赞助支持** button in the top bar opens a modal with the developer's WeChat Pay personal QR code (embedded offline as a data URI, no network request), three-step instructions and a payee-verification reminder; sponsorship is optional and unlocks nothing.
- **9 demo presets** (fictional company names, no default codes), autosave to local storage, JSON config backup/import, reset, and a responsive desktop / tablet / mobile layout.
- **100% client-side** — reference images and parameters never leave the browser.

## Quick start

### Online

If GitHub Pages is enabled for this repository, open:

<https://qingyu0x3f.github.io/ChopWright/>

To enable it: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`**, then save. `index.html` is ready at the repository root.

### Offline

1. Download [`index.html`](index.html) and double-click it in Chrome or Edge.
2. Pick a preset on the left, edit the company name and bottom text, then fine-tune in the right panel.
3. Optional: upload a scan under **参考底图**, align it, and compare against the reference.
4. Open **做旧** for the aged-ink texture, then click **导出 PNG**.

Or clone the repository and open `index.html` directly.

## Usage

### Arc text (company name)

The company name is centered at the top of the seal. Controls: font, size (em, mm), stroke weight (0–100), letter spacing (gap between ink edges, mm), condensed width (35–160%), and distance from the outer ring (mm). The live readout shows ink height, arc span, character-center radius and actual ring gap. A red/orange warning appears if the arc exceeds a full circle or collides with the bottom text, code or star.

### Bottom text, inner line and code

The bottom text stays horizontal and centered by default, with its own font, size, weight, tracking, width and X/Y position. An optional inner line (e.g. `印染加工`) sits above it, and an optional anti-counterfeit number follows the bottom arc. All three are independent and can be hidden.

### Reference overlay

Supports PNG / JPG / WebP / GIF; paste with `Ctrl+V` or drop a file into the page. In the canvas: drag to move, wheel to zoom (≈8%–800%), `Shift` + drag to rotate. **自动对齐外环** detects the red ring and scales it to the 42 mm outer ring. The overlay is shown in multiply mode and is never exported; **辅助线** and **2.5 mm 网格** can be toggled independently.

### Aged ink

The **做旧** tab turns the clean vector impression into a realistic stamped / scanned texture. It only changes ink density, grain, dropout and edge roughness — never the glyphs, text positions or seal geometry.

- Five sliders (0–100%): intensity, mottling, grain, dropout, edge roughness.
- Light / Standard / Heavy presets; **换一种印迹** changes only the deterministic texture seed (`#1000–#9999`).
- Same settings + seed produce the same texture in the preview and in every export.
- Turning aging on does not affect the clean export; with the switch off (or intensity 0) the output is byte-identical to the clean seal.

### Parameter extraction (v1.2)

Load a reference image (a clear scan or photo of the seal you want to redraw), align it, then click **从参考图提取参数**. The tool measures the red ink geometry and shows a review table: each row carries the measured value, the current value and the deviation, and is checked only when the measurement is confident. Tick the rows you want and apply — the inputs update through the normal undo history, so `Ctrl+Z` reverts an applied row. The measurements cover the outer-ring width, star size and vertical offset, arc-text gap / size / spacing, bottom-text Y position and size, and the arc-code radius and size. Low-confidence rows (no code found, a two-line bottom text, or a noisy scan) are left unchecked — compare against the overlay and set them manually.

### Export & backup

- 1024 / 2048 / 3072 / 4096 px; transparent or white background; DPI embedded for the chosen diameter, so at 42 mm the 1024 px export ≈ 42 mm (≈619 DPI) in Word / PDF.
- Default filename: `公司名称_底部文字_42mm_尺寸px.png`, editable before export.
- Parameters and overlay state autosave to `localStorage`; **配置备份** exports / imports a JSON config (without the reference image).
- **重置** restores the default `示例 · 合同章` preset and clears the overlay, aging and adjustments.
- Only the seal is exported: reference image, guides and grid are excluded.

## Presets

Nine round-seal layouts are included, covering common Chinese company chop styles: contract seal, no-bottom-text public seal, two-line inner text, goods-received seal, long company name, large-character contract seal, thick bottom text without code, and a 13-character contract seal. Preset labels are in Chinese; the tool UI is Chinese. All nine use fictional demo company names (e.g. `示例纺织品销售有限公司`) and carry no bottom code by default — type your own name and enable **底部弧形编号** to add a number.

> **Demo data notice:** all company names, anti-counterfeit codes and sample seals in this repository (including the 9 presets and screenshots) are fictional demo data. No real company seal images, scans or contract files are included. The default anti-counterfeit codes were removed from the presets; any sample numbers shown in the interface are placeholders.

## Support the project / 赞助支持

The app includes a **赞助支持** (Support) button in the top bar that opens a sponsor dialog with the developer's WeChat Pay personal QR code, embedded as a base64 image in the single HTML file — opening or closing the dialog makes no network requests. Sponsorship is entirely optional and unlocks nothing: every feature is free.

- The QR code is a **personal WeChat collection code** (scan-to-transfer); there is no automated payment flow, order, invoice or refund.
- The dialog includes a reminder to verify the payee name before entering an amount, and never pre-fills an amount.
- Builds made without a QR image show a 「收款码准备中」 placeholder instead of a broken image — the screenshot above shows that placeholder state; rebuild with `assets/wechat_qr.png` to display the real QR code.
- To build with your own QR code, place `wechat_qr.png` (and optionally `sponsor.json`) under `assets/` and run `python build.py`; see `assets/README.txt` in the build workspace.

## Verification

- Tested in **Chrome 158** on Windows; 33/33 automated end-to-end checks passed for the aged-ink release (clean output byte-identical to v1.0, deterministic exports, preview/export consistency, responsive layout and accessibility checks).
- The reference overlay, export pipeline, config round-trip and reset flow were exercised in the same suite.
- The export path is deterministic: the same state and texture seed produce the same PNG.
- After the 33-check suite, the demo presets were anonymised (fictional company names, default codes removed, default bottom text moved down 1 mm). Only preset data, labels, placeholders and two text positions changed; the rendering, aging, export and config code is unchanged. The final build was re-checked by the maintainer: all 9 presets load without warnings or codes, clean/aged exports and the export modal work, and no console or page errors occur. The full 33-check suite was not rerun on this final demo build.

### v1.2 acceptance

- A 9-check smoke suite (API surface, five parameter sections, export modal, reference overlay, rendering, zero console/page errors) passes on the v1.2 build.
- Parameter extraction was validated by rendering known presets to PNG and feeding them back as reference images: for contract / two-line / goods-received layouts the recovered values match the ground truth within measurement noise (e.g. outer ring ±0.05 mm, bottom-text Y ±0.2 mm, arc-text gap ±0.1 mm), and layouts without an arc code correctly produce no code row.
- The welded bottom-text + arc-code case (the code arc touching the bottom-text ink) is detected through a rejected-cluster fallback rather than blind clustering.
- Extraction on real scans depends on the scan quality; low-confidence rows are left unchecked by design.

### v1.3 acceptance

- A 9-check smoke suite passes on the v1.3 build with zero console/page errors and no regressions to existing features.
- Sponsor dialog: the button is visible in the top bar; it opens a `role="dialog"` / `aria-modal="true"` modal with the title, three-step instructions and payee reminder; focus moves to the close button; ×, footer close, backdrop click and Esc all close it and clear the body scroll lock; Esc priority does not interfere with the export / reset / extract dialogs.
- Embedded-QR state (tested with a temporary test QR): the PNG data URI (420×420) renders with the placeholder hidden; unconfigured builds show the 「收款码准备中」 placeholder without a broken image.
- Responsive: the dialog fits within the viewport at 1440 / 1280 and narrow widths (~500×802 and 778×802); the QR frame stays square, the image never overflows, and the top-bar button is not clipped.

## Known limitations

- The outer ring diameter is adjustable between **38–45 mm**; other diameters are not supported yet.
- Fonts are taken from the system. Windows gives the closest match (SimSun, STZhongsong, STSong, etc.); other systems fall back to serif fonts.
- Parameter extraction expects a reasonably clear, roughly upright red-on-white scan; heavily smudged, rotated or cluttered scans yield unchecked (low-confidence) rows.
- The aged look simulates ink texture only — no paper creases, stains, motion blur or perspective warping.
- Clipboard copy, non-Chromium browsers, physical printing and very-low-memory 4096 px runs were not separately tested.
- Export targets are 1024–4096 px; there is no SVG / PDF vector export.
- Sponsorship uses a personal WeChat collection QR code: transfers are manual; no automated payment, orders, invoices or refunds are provided.

## Intended use

This tool is intended for **authorized** seal layout, proofing, redrawing and archival work only. Do not use it to forge, alter or misuse official seals, company chops or any other instrument. You are responsible for complying with the laws and regulations that apply to you.

## License

[MIT](LICENSE) © 2026 QingYu

## Changelog

- **v1.3** — sponsor support: top-bar 赞助支持 button and sponsor dialog with an embedded WeChat Pay personal QR code (base64, offline), three-step instructions, payee-verification reminder and multiple close paths; the build script reads `assets/wechat_qr.*` + optional `assets/sponsor.json` and falls back to a placeholder when unconfigured.
- **v1.2** — seal diameter 38–45 mm; parameter extraction from the reference image (review table with confidence checks, undoable apply); undo/redo history (60 steps); split bottom-text + arc-code measurement; README acceptance record.
- **v1.1** — aged-ink engine (Light/Standard/Heavy presets, five fine controls, deterministic seeds), anonymised demo presets, export modal with live preview.
- **v1.0** — arc text, bottom text / inner line / arc code, ring & star, CAD-style reference overlay, transparent PNG export, 9 presets.
