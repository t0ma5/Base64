# 🔐 Base64 Encode & Decode

[![Live](https://img.shields.io/badge/Live-6464.pages.dev-0a84ff)](https://6464.pages.dev/)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Client--Side-green)](#-privacy)
[![Dependencies](https://img.shields.io/badge/Dependencies-Zero-brightgreen)](#-technical-details)
[![License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

A private Base64 encoder and decoder for **text and files**. Everything runs in your browser. Your text and files never leave your device.

**Use it:** <https://6464.pages.dev/>

![Text tab: text on the left, live Base64 on the right](screenshot.png)

## 🌟 Features

### 🔤 Text ↔ Base64
- Side-by-side panes that update both ways as you type: text → Base64, or Base64 → text
- Full UTF-8 support (accents, Cyrillic, CJK, emoji), unlike plain `btoa()`
- **Safe for links**: URL-safe output (`-` `_`, no `=` padding) for JWTs, URLs and file names
- **Short lines**: MIME line wrapping at 76 characters
- Tells you when the Base64 is a file, not text, and points you to the right tab
- **Clear** can be undone

### 📄 File to Base64
- Drop a file anywhere on the page or click to browse (keyboard works too), up to 50MB
- Shows the file's name, size and type, with a **Choose another** button
- Turn the `data:` URI prefix on or off (`data:image/png;base64,...` or plain Base64)
- Copy the result, or save it as a text file

### 📝 Base64 to file
- Decodes live as you paste: no convert button. The file appears in the right-hand pane.
- Accepts a `data:` URI (with parameters like `;charset=utf-8`) or plain Base64
- Lenient input: line breaks, URL-safe characters and missing padding are all fine
- **Detects the file type from the bytes** (PNG, JPEG, GIF, WebP, AVIF, HEIC, PDF, Word, Excel, PowerPoint, OpenDocument, EPUB, ZIP, GZIP, RAR, 7z, MP4, MKV, WebM, MP3, M4A, OGG, FLAC, WAV, fonts, WASM, EXE, SVG, JSON, XML, HTML, text …) when there is no MIME type
- Preview for images and text before you download
- Picks the file extension from about 180 known MIME types, or you set the filename

### 🛡️ Privacy & Security
- No uploads, no cookies, no analytics, no external resources
- Strict **Content-Security-Policy** with `connect-src 'none'`: the browser blocks the page's scripts from making network requests
- Pasted input is shown only as escaped text, so a crafted `data:` URI cannot inject HTML

## 📊 How It Works

```mermaid
graph TD
    A[Start] --> B{Choose tab}
    B -->|Text| T1[Type text or paste Base64]
    T1 --> T2[UTF-8 encode / decode live]
    T2 --> T3[Copy result]

    B -->|File to Base64| C[Select or drop file]
    C --> E[Read file in browser]
    E --> F[Encode to Base64]
    F --> H[Copy or save as text file]

    B -->|Base64 to file| D[Paste Base64 or data URI]
    D --> I[Normalise and validate]
    I --> J[Decode to bytes]
    J --> K[Detect type from MIME or magic bytes]
    K --> L[Preview]
    L --> M[Download file]

    style A fill:#1a2233,color:#fff
    style T3 fill:#12301a,color:#fff
    style H fill:#12301a,color:#fff
    style M fill:#12301a,color:#fff
```

## 🚀 Usage

### Text
1. Open the **Text** tab (the default).
2. Type in the **Text** pane and the Base64 shows up on the right. Or paste Base64 into the **Base64** pane and the text shows up on the left.
3. Switch on **Safe for links** or **Short lines** if you need them.
4. Click **Copy** on either pane.

### File to Base64
1. Open the **File to Base64** tab.
2. Drop a file, or press **Choose a file**.
3. Switch **Start with the file type** (the `data:` prefix) on or off.
4. Click **Copy**, or **Save as text file** for large results.

### Base64 to file
1. Open the **Base64 to file** tab.
2. Paste a `data:` URI or plain Base64.
3. The right-hand pane shows the detected type, size and a preview.
4. Optional: change the file name, then click **Save file**.

You can link straight to a tab: `#text`, `#to-base64`, `#from-base64`.

## 💡 Use Cases

```html
<!-- Embed an image inline -->
<img src="data:image/png;base64,iVBORw0KGgoAAAA..." />
```

```json
{ "document": "data:application/pdf;base64,JVBERi0xLj..." }
```

- Decode API payloads, email parts (MIME) and URL-safe tokens
- Put binary data in JSON, environment variables or config files
- Send small files over text-only channels

## 🔧 Technical Details

| Feature | Detail |
|---------|--------|
| Encoding | Base64 and Base64url (RFC 4648) |
| Text encoding | UTF-8 (`TextEncoder` / `TextDecoder`) |
| Max file size | 50 MB |
| Dependencies | None: one HTML file with inline CSS, JS and font, plus a small `404.html` |
| Look | Flat and dark, set in Montserrat, responsive (side-by-side panes on desktop, stacked on phones) |
| Browsers | Current Chrome, Edge, Firefox, Safari, Opera |
| Security | Content-Security-Policy in a `<meta>` tag in `index.html`, so it also applies when you open the file locally |
| Hosting | Cloudflare Pages, extra security headers in [`_headers`](_headers) |

## ⚙️ Run It Yourself

Open `index.html` in a browser, or serve the folder:

```bash
git clone https://github.com/t0ma5/Base64.git
cd Base64
python -m http.server 8000
# open http://localhost:8000
```

Deploy to Cloudflare Pages (only the site files; the screenshot is the link preview image):

```bash
mkdir -p dist && cp index.html 404.html _headers OFL.txt screenshot.png dist/
npx wrangler pages deploy dist --project-name 6464 --branch main
```

## 🔒 Privacy

**This tool collects no data.** Files and text are processed in your browser's memory. Nothing is uploaded, stored, or tracked, and no cookies are set. The Content-Security-Policy blocks every network request from the page.

## ⚠️ Limitations

- Maximum file size: 50MB (browser memory)
- Results over 1,000,000 characters are only partly shown in the text box. **Copy** and **Save as text file** give you the full result.
- Needs JavaScript

## 📝 License

[MIT](LICENSE) © 2026 t0ma5

The embedded font Montserrat is under the [SIL Open Font License](OFL.txt).
