# Hidden in Plain Sight

An interactive research website on digital watermarking and steganography, produced for IOT6002U Research Informed Professional Practice (Assessment 002: Research Output).

**Live site:** https://YOUR-USERNAME.github.io/hidden-in-plain-sight/

## What's on the site

| Section | What it demonstrates |
|---|---|
| Lab 1: Pixels | Least significant bit (LSB) steganography. Hides a message in an image, shows the bit plane, measures image quality (PSNR), and shows how fragile the method is when noise is added. |
| Lab 2: Text | Zero-width Unicode characters used as an invisible text watermark, with an encoder, an x-ray view and a decoder. The site's own opening paragraph carries one. |
| Lab 3: AI text | A simplified green-list watermark for AI-generated text, with a z-score detector and a paraphrasing attack. It compares context-based and fixed (unigram) green lists. |
| Lab 4: Light switch | Text that is only visible in light or dark mode, showing how one page can carry content only some readers see. A "Show hidden" button reveals everything for accessibility. |
| Findings | The research argument. |
| Sources | All sources, with host and peer-review status. |

## Running it

The whole site is one file, `index.html`, with no build step and no dependencies. Open it in any modern browser, or view the live link above.

## Security and privacy

- Everything runs in the visitor's browser. There is no server, database, login, analytics or tracking.
- Images and text entered into the demos never leave the visitor's device.
- The only external request is to Google Fonts for the typefaces.
- Every value that is inserted into the page as HTML is escaped first, so nothing can be injected.

## Accessibility

- The layout adapts to phones, tablets and desktops.
- All controls can be reached by keyboard, have visible focus outlines and are at least 44px tall.
- The page respects the reduced-motion setting.
- Content hidden by the light/dark effect can be revealed with the "Show hidden" button.

## Use of generative AI

The website code was written with the help of generative AI (Claude, by Anthropic), as permitted under the assessment's amber AI guidance for agentic AI coding. The research, source selection, analysis and conclusions are the author's own. See the research process evidence document for full disclosure.
