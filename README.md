# Dolphin Document Preview

Read and compare documents directly in Dolphin’s **F11 Information panel**. Select a file to see its preview, scroll through the pages, and zoom in to read the text. This is useful when sorting scans, checking whether both sides were scanned, or finding the right document in a folder of similarly named files.

**[Download for Debian 13 (amd64)](https://github.com/50er-create/dolphin-document-preview/releases/download/v1.0.0/Dolphin-Vorschau-Debian-13-amd64.zip)** · [Release v1.0.0](https://github.com/50er-create/dolphin-document-preview/releases/tag/v1.0.0)

## Install and try it

1. Download and extract the ZIP. Close any open Dolphin windows.
2. Open a terminal in the extracted `Dolphin-Vorschau-Debian-13` folder and run:

   ```bash
   bash installieren.sh
   ```

   The script installs the modified Dolphin packages and preview dependencies from Debian. It needs administrator access and an internet connection.
3. Start Dolphin, press **F11**, and select a local PDF, ODT, or DOCX file.

| While pointing at the preview | Action |
| --- | --- |
| Mouse wheel | Scroll the current page and move between pages at the edges |
| Ctrl + mouse wheel | Zoom in or out |
| Ctrl + 0 | Fit the current page |
| Left-click and drag when zoomed in | Move around the page |

With a page fitted to the panel, the wheel moves directly between pages. Multi-page scrolling was tested with PDF, ODT, and DOCX. Common Office files are rendered using LibreOffice, so the first preview may take a moment. TXT and Markdown are shown as plain text.

## Screenshots

**Select a PDF to preview page 1 directly in Dolphin.**

![Dolphin with a selected sample PDF and page 1 of 3 in the Information panel](dolphin-preview.png)

**Scroll to page 2 and zoom in to read the text.**

![A zoomed sample PDF on page 2 of 3 in the Information panel](dolphin-preview-zoom.png)

## Kurz auf Deutsch

Mit der **F11-Vorschau** kannst du Dokumente direkt im Dateimanager lesen und vergleichen. Lade das ZIP oben herunter, entpacke es und starte im entpackten Ordner `bash installieren.sh`. Öffne anschließend Dolphin und drücke **F11**. Über der Vorschau scrollst du mit dem **Mausrad**, zoomst mit **Strg + Mausrad** und passt mit **Strg + 0** die aktuelle Seite wieder ein.

## Source and license

This is an unofficial build based on KDE Dolphin and the Debian source package. The release ZIP includes the corresponding source code, the patch, license notices, checksums, and instructions for rebuilding. The motivation is documented in [KDE feature request #431404](https://bugs.kde.org/show_bug.cgi?id=431404).
