# Scano (QR Code Generator)

Scano is the new name of QR Code Generator: the tool names now end in "o", after Wicaksono. The address stays the same.

**Make a QR code for a link or text, with your colours, error correction and an optional logo, and download PNG or SVG for print. Free, no sign-up, no watermark, no expiry, and nothing leaves your computer.**

Live at **[rizky-wicaksono.github.io/qr-code-generator](https://rizky-wicaksono.github.io/qr-code-generator/)** · Indonesian interface: [`?lang=id`](https://rizky-wicaksono.github.io/qr-code-generator/?lang=id)

Built by [Rizky Wicaksono](https://rizky-wicaksono.github.io) as part of a public experiment in *public relations engineering*.

Part of the **[PR Engineer Toolkit](https://github.com/rizky-wicaksono/pr-engineer-tools)**: small, free tools for the repetitive parts of public relations work.

<img src="docs/demo.gif" alt="Scano demo: paste a link, get a QR code, download PNG or SVG" width="480">

![Qr Code Generator screenshot](docs/screenshot.png)

## The PR problem it solves

QR codes end up on event backdrops, press kits, invitations and business cards. Most free generators online make a *dynamic* code: it points to their redirect link, not yours. Months later the redirect expires or asks for a subscription, and the code on everything you already printed stops working.

This tool makes a plain, static QR code that opens your link directly, so it works for as long as your link does. Optional UTM tags let you see in analytics which printed item people scanned.


---

## What it does

1. **Link or plain text.** For links it adds `https://` to a bare domain and shows the final link. Optional UTM fields (`utm_source`, `utm_medium`, `utm_campaign`) add campaign tags so visits from each printed item show up separately in analytics.
2. **Look.** Code and background colour, with the contrast ratio and a warning below 4.5:1 or when the code is lighter than its background. Error correction L, M, Q or H. Quiet zone 0 to 8 modules (4 is the standard).
3. **Logo.** An optional image in the middle, 10 to 24% of the code width, on a background-colour box. Error correction is forced to H while a logo is on.
4. **Checks.** Warnings for low contrast, inverted colours, a quiet zone under 4, dense codes (version above 10), `http://` links, spaces in links, and data too long for a QR code. A minimum print size is shown for the current code.
5. **Export.** PNG at 512, 1024, 2048 or 4096 px, and SVG (one path for the modules, the logo embedded as a data URL).

**It cannot scan its own output.** Scan the downloaded file with two phones, at the size you will print it, before anything goes to the printer.

## Privacy

- Everything runs in the browser tab. The page's Content Security Policy sets `connect-src 'none'`, so it cannot send anything anywhere.
- Nothing is stored. No accounts, analytics, cookies or third-party code. Fonts and the QR library are self-hosted.

## Files

```
index.html     the page and its layout CSS
app.js         interface, checks, drawing (SVG and canvas) and downloads
qrcodegen.js   Project Nayuki's QR Code generator library, compiled from qrcodegen.ts (MIT)
theme.css      shared look with rizky-wicaksono.github.io, File Shrinker and the Meeting Minutes Maker
fonts/         Manrope, self-hosted
licenses/      Manrope (OFL) and qrcodegen (MIT) licenses
```

`qrcodegen.js` is [nayuki/QR-Code-generator](https://github.com/nayuki/QR-Code-generator) `typescript-javascript/qrcodegen.ts` at commit `9a217d4`, compiled with `tsc --target es2017` and otherwise unmodified.

This repository is served as-is by GitHub Pages at `rizky-wicaksono.github.io/qr-code-generator/`. There is no build step. To try it locally, run `python3 -m http.server` in this folder and open `http://localhost:8000/`.

More tools: **[rizky-wicaksono.github.io/tools](https://rizky-wicaksono.github.io/tools/)**

## License

The code in this repository is released under the [MIT License](LICENSE). Third-party fonts and libraries keep their own licenses, listed in `licenses/`.
