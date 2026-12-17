# Offline PDF to Text & Markdown (with OCR)

A Chrome extension by WrenTools. Turn a PDF into plain text or Markdown on your own computer, scanned pages included.
No upload, no page limit, no account.

Install it from the [Chrome Web Store](https://chromewebstore.google.com/detail/pegdoilhklakigmdkjhabmgfbejoklbi).

## Quick answers

- **Can I convert a PDF to text without uploading it?** Yes. The PDF is never sent to us or anyone else: a dropped PDF
  is read with your network switched off, and the one request the extension makes is for the PDF your tab already
  shows, from the site it came from.
- **How do I use it?** Click the button (or press Alt+Shift+G) on a tab showing a PDF, and its reader opens beside it
  with the text. Anywhere else, it opens a page where you can choose or drop a PDF. Switch between plain text and
  Markdown, then Copy or Save it as a file.
- **Does it read scanned PDFs?** Yes, in English, Spanish, French, German, Portuguese, Italian, Russian, Chinese
  (Simplified and Traditional), Japanese, Arabic, Hebrew or Persian, with the text recognition engine (Tesseract) built
  into the extension.
- **Does the Markdown keep the structure?** Yes. Headings are worked out from the type sizes, lists stay lists, and
  lines broken across the page are joined back into paragraphs. Columns are read in order, tables are rebuilt as
  Markdown tables, and running heads and page numbers are left out (it tells you how many).
- **Is it free?** Yes. No account, no sign-in, no tracking.
- **¿En español?** Sí: *PDF a texto y Markdown sin conexión (con OCR)*. La interfaz de la extensión (botones y
  mensajes) está en español cuando Chrome está en español.
- **Em português?** Sim: *PDF para texto e Markdown offline (com OCR)*. A interface da extensão (botões e mensagens)
  fica em português quando o Chrome está em português do Brasil.

## Reads on your computer

Each page's text is taken with pdf.js. A page with no text, such as a scan, is read at up to 300 dpi. It starts in the
language you last picked, or else in your browser's language when it is one of them; pick another and the PDF is read
again. The language you pick is for scanned pages; text that is already in the PDF is taken from the PDF itself.

Scanned pages are straightened before they are read (tested up to 15 degrees), a two-column scan is read one
column at a time, and running heads and page numbers are left out of scanned pages too.

## Asks for very little

It asks for three permissions. `activeTab`: it can't see a tab until you click its button or press its shortcut.
`storage`: it remembers the language you last picked for scanned pages, on your computer, and nothing else.
`sidePanel`: it shows its reader beside the tab. The [privacy policy](privacy.md) says what it handles.

## Good to know

- Vertical Chinese and Japanese text is not read.
- Tables are rebuilt from the text a PDF carries, not from scanned pages, and only when their columns are spaced apart.
  Images are not rebuilt.
- A word that has its own hyphen and is broken at the end of a line ("self-" then "selected") can come out joined.
- A PDF that needs a password is not opened, and one whose owner does not allow copying its text is not read.
- The PDF engine, the recognition engine and its 13 language models are inside the extension, so the download is large
  (under 30 MiB).
- Its sister extension, [Wren Offline OCR](../offline-ocr/README.md), copies text from a part of a web page you select, or from a picture you choose.
- For many PDFs at once, or a pipeline your code runs, there is our
  [PDF to Text & Markdown Extractor](https://apify.com/wrentools/pdf-text-markdown-extractor) Actor on the Apify Store. It reads PDFs on Apify's
  servers, so the files are sent there, and costs $0.002 a PDF plus $0.0001 a page. It does not read scanned pages;
  our [Image & Scanned PDF OCR](https://apify.com/wrentools/scanned-pdf-image-ocr) Actor does, at $0.003 a page.

Questions and problems: [sah.assetholding@gmail.com](mailto:sah.assetholding@gmail.com).
