# Out of the غيط

**A calm, private reading space for people who read to learn.**
Paste an article, import a link or open a file, then read, highlight, translate, listen and keep what matters, all in one place and with no account.

> **بالعربي:** أداة قراءة هادئة تجمع القراءة والتظليل والترجمة والاستماع للنطق وتصدير الملاحظات في مكان واحد. تعمل من ملف HTML واحد، وبياناتك تبقى في متصفحك. هذا إصدار أولي مفتوح المصدر، أشاركه زكاةً للعلم وابتغاءً لوجه الله، وأرحب بكل من يريد تجربته أو تطويره.

**Status:** early release. It works as a single file, it is still evolving, and it has known limits (see below).

## Why it exists

When you read in a language you are learning, you jump between the article, a translator, a dictionary and a pronunciation tool. Focus is lost every time. This project tries to keep the whole loop in one quiet window: read, select, understand, listen, remember.

## What works today

**Bringing text in**
- Paste text, or write in a full-screen editor with find & replace and cleanup tools (join broken lines, strip markdown, tidy spaces). Drafts are saved automatically.
- Import a link. The tool tries the page directly, then public helper services, then a text-extraction service, and cleans the result (removes menus, ads and related-article blocks, keeps headings and lists).
- Open `.pdf`, `.docx`, `.html`, `.txt` and `.md` files (selectable text only; scanned PDFs have no text to read; old `.doc` is not supported).
- Add more text to an existing article as separate parts, edit or delete a part, and undo the last addition.
- A bookmarklet to send the page you are on.

**Reading**
- Right-to-left and left-to-right text are handled per paragraph, so Arabic and English can live in the same article.
- Themes (auto, light, sepia, dark), text size, 12 English and 12 Arabic font choices, bionic reading (Latin text), tap-to-focus a paragraph, snap-to-lines scrolling, a bar that hides while you read, progress and time left.

**Interacting with text**
- Select text to highlight it in four colours, add a note, copy it, translate it (Arabic ⇄ English) or listen to how it is pronounced. Pronunciation is independent from translation.
- A highlight that spans several paragraphs is one highlight: deleting or recolouring it affects all of it.
- Saved translations and highlights are listed in one panel and can be exported to **Markdown (for Obsidian/Notion)** or plain text.

**Listening**
- Read-aloud using your device's built-in voices, with the current sentence and word tracked on screen, speed control, a voice picker, previous/next sentence, and skip by 3, 5 or 10 seconds (the skip is an estimate; see limits).

**Keeping track**
- Daily reading goal ring, streak, reading speed and total time.

**Your data**
- Stored in your browser (IndexedDB for articles, localStorage for settings). Export and import a full backup; the tool reminds you to back up and asks the browser to keep the data persistent.

## Run it

No build step, no dependencies.

1. Download `index.html` and open it in a modern browser, **or**
2. Host the folder (for example with GitHub Pages: *Settings → Pages → deploy from branch*), **or**
3. Run locally: `python3 -m http.server` and open `http://localhost:8000`.

Add `?selftest` to the address to run a small built-in self-check.

## Works offline?

- Reading, highlighting, notes, editing, stats, backup and read-aloud with a local voice work without internet.
- **Needs internet:** importing links, translating, and the first load of the PDF reader and web fonts. The *Offline pack* button in settings downloads the PDF reader and your chosen fonts once so they work afterwards.

## Privacy and external services

Your library is not uploaded anywhere by this tool. Some features contact third parties **only when you use them**, and a switch in settings (*Online helpers*) turns them off:

| Feature | Service | What is sent |
|---|---|---|
| Translation | Google Translate (unofficial public endpoint) | The selected text |
| Link import | The page itself, `corsproxy.io`, `allorigins.win`, `codetabs.com`, `r.jina.ai` | The link you entered |
| PDF reader | `cdnjs.cloudflare.com` (pdf.js, cached afterwards) | Nothing from your content |
| Web fonts | Google Fonts (cached afterwards) | Nothing from your content |

These are free third-party services; they can change, slow down or stop working at any time.

## Known limits

- Library cap of 1000 articles and about 1.5 million characters per article.
- The seconds-skip in the audio player is estimated from speech speed, because browsers do not expose a real audio position for speech.
- Word-by-word tracking depends on the selected voice reporting word events; some voices only allow sentence tracking.
- Translation uses an unofficial endpoint and is limited to Arabic ⇄ English.
- Some sites block automatic reading (logins, paywalls); paste the text instead.
- The code is one large HTML file with no automated test suite beyond `?selftest`. Browser coverage has not been formally tested.

## Roadmap

See [ROADMAP.md](ROADMAP.md). Contributions are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## License

[MIT](LICENSE) © 2026 Abdulrahman Muhammad
