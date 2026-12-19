# Wren Offline OCR: Copy Text from Screen

A Chrome extension by WrenTools. Select part of a page, a picture or a paused video and copy its text. The OCR runs on
your computer; nothing is uploaded.

Install it from the [Chrome Web Store](https://chromewebstore.google.com/detail/mfaolaapfbdmfilfgjgcpkdgfimljdpj).

## Quick answers

- **Can I copy text from an image in Chrome without uploading it?** Yes. The text recognition (Tesseract) is built into
  the extension, it works with your network switched off, and it contains no code that contacts a server.
- **How do I use it?** Click the Wren OCR button (or press Alt+Shift+O), drag a box over the text, and press Copy in
  the panel that appears. Or right-click a picture and choose "Copy text from this image".
- **What can it read?** Text you can't select: words in a picture, a paused video, a slide, a chart, a screenshot of
  an error, a PDF open in Chrome.
- **Which languages?** English, Spanish, French, German, Portuguese, Italian, Russian, Chinese (Simplified and
  Traditional), Japanese, Arabic, Hebrew and Persian, and vertical Japanese and Chinese, all offline. It starts in your
  browser's language when that is one of them, and in English otherwise.
- **Can it read a QR code on a page?** Yes. Drag a box over the code, or paste a screenshot of it on its page: the
  code's text appears with a Copy button, and a web address comes with a link to open it. Nothing opens until you click.
- **Is it free?** Yes. No account, no sign-in, no tracking.

## Reads the text in the order you would

- Keeps columns apart: a two-column article or a row of dashboard cards is read one column at a time, not across.
- When you paste, drop or choose a scan or photo of a page that is tilted (tested up to 11 degrees), it is straightened
  before it is read.
- Words it is less sure of are underlined, so you know where to look.
- Join the lines into sentences, or put it all on one line, before you copy. Code keeps its lines.

## Asks for very little

It can't see a page until you click its button, press its shortcut or choose "Copy text from this image", and then only
the page in front of you. It remembers only your settings (the language you picked and the two line options), on your
computer, and never what you read or where. Its permissions are `activeTab`, `scripting`, `offscreen`, `contextMenus`,
`storage` and `sidePanel`; the [privacy policy](privacy.md) says what each one is for.

## Good to know

- Made for printed and on-screen text, not handwriting.
- On pages Chrome closes to extensions, such as its settings pages, it says so, and you can paste, drop or choose a
  screenshot instead.
- Small text full of symbols (code, for example) can come out with a character wrong, so check it before you rely on
  it.
- Vertical Chinese, small text most of all, can come out with characters wrong, numbers set across a vertical column
  can too, and Latin letters and numbers set sideways in vertical text are not read, so check vertical text before you
  rely on it.
- The recognition engine and its language models are inside the extension, so the download is large (under 30 MiB).
- Its sister extension, [Offline PDF to Text & Markdown (with OCR)](../offline-pdf-text/README.md), turns a PDF into
  plain text or Markdown on your own computer, scanned pages included.
- Another sister extension, [Offline Photo Info](../photo-info/README.md), shows what a photo hides (the place it was taken,
  the camera, the date) and saves a copy without it, on your own computer.
- For many images or scanned PDFs at once, or OCR in a pipeline your code runs, there is our
  [Image & Scanned PDF OCR](https://apify.com/wrentools/scanned-pdf-image-ocr) Actor on the Apify Store. It reads them on Apify's servers,
  so the files are sent there, and costs $0.003 for each image or page it reads.

Questions and problems: [sah.assetholding@gmail.com](mailto:sah.assetholding@gmail.com).
