# Extract Studio: PDF extraction demo

An 89-page graduation thesis goes in, and 879 regions come out: headings, tables, diagrams, formulas. Click a box on the page to read what was extracted from it. 59 s.

[![Watch the demo](thumbnail.jpg)](#watch-the-demo)

## Watch the demo

<!-- VIDEO: drag extract-studio-demo.mp4 onto the line below, in the GitHub web editor. The GIF can go once the player is there. -->



https://github.com/user-attachments/assets/b3a9a806-3839-415d-82db-a789c23b7a0a



[Download the video (9 MB)](https://github.com/HungThai31/extract-studio-demo/raw/main/extract-studio-demo.mp4)

## What happens in the video

| Time | On the page | What was extracted |
|---|---|---|
| 0:00 | Cover page | Title, names and dates as separate regions |
| 0:06 | Scanned and handwritten forms | The layout: each section of the form in its own box |
| 0:16 | System diagram | The cropped image and an AI-written description |
| 0:23 | Table of project phases | All 9 rows and 3 columns, as a real table |
| 0:29 | Flowchart | The cropped image, the steps and the order they run in |
| 0:35 | Two formulas | LaTeX, rendered next to the original |
| 0:44 | Screenshot of a web page | The cropped image, a description and the text inside it |
| 0:52 | Table of test results | Copied with one click, ready to paste into Excel |
| 0:56 | Whole document | Download as Markdown or JSON |

## How it works

`PDF → page images → layout detection → text, table and formula recognition → descriptions → structured document`

- **Layout:** PP-DocLayoutV4 finds the regions on each page and their reading order.
- **Recognition:** PaddleOCR-VL reads each region: text, tables with merged cells, formulas as LaTeX.
- **Text layer:** when a PDF has real text, it fills in words the model missed.
- **Descriptions:** a vision model (Qwen3-VL) describes figures and screenshots.
- **Output:** one document tree with the position of every region, as JSON or Markdown.

Everything in the video ran on one Apple M2 computer with 16 GB of memory. No page left the machine. The 89 pages took 23 min 35 s; the video starts once that is done.

## Notes

- The document is my own graduation thesis. Other people's names, signatures, scores and the client's name are covered.
- The app and its results are real. The recording was scripted, with the pointer and the captions added.
- Handwriting: the layout is found, but the handwritten words are not read reliably yet.
- Descriptions are written by a small model and can be wrong. The app says so next to each one.
- The source code is private. I'm happy to walk through it on a call.

## Contact

Hung Thai, AI Engineer · [hungthai31.github.io](https://hungthai31.github.io)
