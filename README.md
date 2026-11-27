# Clearpath Dispatch

A responsive HTML email newsletter featuring practical resources on HTML foundations, responsive design, and accessibility.

## Preview

Live preview: https://amal-0x.github.io/Code-Responsive-HTML-Email-Template-with-Inline-CSS-for-Suresh-Kumar/newsletter.html

## Features

- Responsive newsletter layout
- Email-friendly table-based structure
- Inline CSS for core presentation
- Embedded media queries for responsive enhancements
- Header, hero section, resource cards, calls to action, and footer
- Resource links to MDN, web.dev, and W3C

## Project Structure

```text
.
├── newsletter.html
├── assets/
├── screenshots/
├── testing/
│   └── TEST_MATRIX.md
├── CONTENT_AND_STYLE_GUIDE.txt
├── RESOURCE_LINKS.txt
├── TECHNICAL_SUMMARY.md
├── TECHNICAL-TESTING-RESULTS.md
└── COMPLETION_NOTE.txt
```

## Testing

### Browser

Tested in Chromium at the following viewport widths:

| Viewport | Result |
|---:|---|
| 288px | PASS |
| 320px | PASS |
| 480px | PASS |
| 600px | PASS |
| 768px | PASS |
| 1200px | PASS |

No horizontal overflow was detected during the recorded browser checks.

### Gmail

- Gmail Desktop: Tested.
- Gmail Mobile (Pixel 7): Tested. Initial mobile rendering issues were identified, and the HTML was updated to address them.
- A successful Gmail retest of the latest updated HTML has not been confirmed.

### Other Email Clients

- Microsoft Outlook: Not tested.
- Apple Mail: Not tested.

See [`TECHNICAL-TESTING-RESULTS.md`](TECHNICAL-TESTING-RESULTS.md) and [`testing/TEST_MATRIX.md`](testing/TEST_MATRIX.md) for testing details.

## Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/amal-0x/justfiles.git
   ```

2. Open `newsletter.html` in a web browser.

No build tools or dependencies are required.

## Technologies

- HTML5
- Inline CSS
- CSS media queries
- HTML presentation tables

## Notes

This project is an HTML email design. Browser rendering does not guarantee identical rendering across all email clients. Outlook and Apple Mail require separate testing.

## Author

Amal P K

GitHub: [amal-0x](https://github.com/amal-0x)
