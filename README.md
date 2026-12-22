# Smithy PDF Tools — Client-Side PDF Reference

A developer-oriented index of the 19 browser-based PDF utilities at [smithypdf.com](https://smithypdf.com/). Every tool on this list runs inside the browser tab: the file is read, transformed and written back on the user's own machine, so the document bytes are never posted to a processing server.

## Why local processing matters

- **No upload surface.** Server-side converters keep copies of documents on disk or in object storage, sometimes for hours. A local tool removes that copy entirely.
- **No transport risk.** Files containing salaries, medical records or signed contracts never leave the device, so there is nothing to intercept in transit or leak from a misconfigured bucket.
- **Predictable data handling.** Because nothing is sent, retention policies, third-party processors and cross-border transfer questions simply do not apply.
- **Works offline.** Once the page and its WebAssembly/JavaScript modules are cached, processing continues without a network connection.

## Tool index

### Editing & Forms

| Tool | URL | Technical note |
|---|---|---|
| PDF Editor | [https://smithypdf.com/pdf-editor/](https://smithypdf.com/pdf-editor/) | Adds text, shapes and images to existing pages by rewriting page content streams locally. |
| Sign PDF | [https://smithypdf.com/sign-pdf/](https://smithypdf.com/sign-pdf/) | Draws, types or imports a signature image and places it as a page annotation in the browser. |
| Fill PDF Forms | [https://smithypdf.com/fill-pdf-forms/](https://smithypdf.com/fill-pdf-forms/) | Writes values into AcroForm fields; field data stays in local memory until export. |
| Markup PDF | [https://smithypdf.com/markup-pdf/](https://smithypdf.com/markup-pdf/) | Highlight, underline and comment layers added as annotations without re-encoding page content. |
| PDF Reader | [https://smithypdf.com/pdf-reader/](https://smithypdf.com/pdf-reader/) | Renders pages with a local PDF engine, useful for opening confidential files without a web viewer service. |

### Combining & Page Layout

| Tool | URL | Technical note |
|---|---|---|
| Merge PDF | [https://smithypdf.com/merge-pdf/](https://smithypdf.com/merge-pdf/) | Concatenates page trees from several documents into one file on-device. |
| Split PDF | [https://smithypdf.com/split-pdf/](https://smithypdf.com/split-pdf/) | Extracts page ranges into separate documents without a round trip to a server. |
| Organize PDF | [https://smithypdf.com/organize-pdf/](https://smithypdf.com/organize-pdf/) | Reorders, rotates and deletes pages by editing the page tree directly. |
| Page Numbers | [https://smithypdf.com/page-numbers/](https://smithypdf.com/page-numbers/) | Stamps numbering onto pages with configurable position and starting value. |
| Compress PDF | [https://smithypdf.com/compress-pdf/](https://smithypdf.com/compress-pdf/) | Re-encodes embedded images and streams to reduce size, all computed in the tab. |

### File Conversion

| Tool | URL | Technical note |
|---|---|---|
| PDF to Word | [https://smithypdf.com/pdf-to-word/](https://smithypdf.com/pdf-to-word/) | Reconstructs editable DOCX output from text and layout data locally. |
| PDF to Excel | [https://smithypdf.com/pdf-to-excel/](https://smithypdf.com/pdf-to-excel/) | Detects tabular regions and exports them to spreadsheets. |
| Images to PDF | [https://smithypdf.com/images-to-pdf/](https://smithypdf.com/images-to-pdf/) | Packs JPG/PNG images into a single PDF without uploading photos. |
| PDF to JPG | [https://smithypdf.com/pdf-to-jpg/](https://smithypdf.com/pdf-to-jpg/) | Rasterises pages to images using the browser's canvas. |
| OCR PDF | [https://smithypdf.com/ocr-pdf/](https://smithypdf.com/ocr-pdf/) | Recognises text in scanned pages locally and adds a searchable text layer. |

### Security & Redaction

| Tool | URL | Technical note |
|---|---|---|
| Protect PDF | [https://smithypdf.com/protect-pdf/](https://smithypdf.com/protect-pdf/) | Applies password encryption; the password is never transmitted anywhere. |
| Unlock PDF | [https://smithypdf.com/unlock-pdf/](https://smithypdf.com/unlock-pdf/) | Removes a known password from a document you own or are authorised to open. |
| Redact PDF | [https://smithypdf.com/redact-pdf/](https://smithypdf.com/redact-pdf/) | Permanently removes underlying content, not just covers it with a black box. |
| Watermark PDF | [https://smithypdf.com/watermark-pdf/](https://smithypdf.com/watermark-pdf/) | Adds text or image watermarks such as "CONFIDENTIAL" or "DRAFT". |

## Notes for integrators

- Prefer true redaction over drawing black rectangles; overlay shapes can leave the original text extractable.
- After compressing, check that text remains selectable if downstream search matters.
- Verify password-protected output opens in a second viewer before archiving it.

## License

Documentation only. Tool names refer to features on smithypdf.com.
