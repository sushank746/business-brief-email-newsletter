# The Business Brief – Email Newsletter

## Project Overview
A responsive HTML email newsletter created for Suresh Kumar Business Advisory.

The newsletter is designed for small business owners in India and presents three practical business resources covering cash flow, pricing, and monthly reviews.

## Project Structure

```text
starter/
├── newsletter.html
├── README.md
├── Email_QA_Matrix.csv
├── Compatibility_Report.csv
├── assets/
│   ├── logo.png
│   ├── hero.jpg
│   ├── resource_01.png
│   ├── resource_02.png
│   └── resource_03.png
├── resources/
│   ├── cash-flow.html
│   ├── pricing.html
│   ├── monthly-review.html
│   ├── planning.html
│   └── preferences.html
└── screenshots/
    ├── 320_1.png
    ├── 375_2.png
    ├── 480_3.png
    ├── 600_4.png
    ├── 800_5.png
    └── 1440_6.png
```

## How to Run Locally

1. Open the project folder in a terminal.
2. Run:

   `python -m http.server 8000`

3. Open your browser and visit:

   `http://localhost:8000/newsletter.html`

4. Keep the `assets` and `resources` folders in the same directory as `newsletter.html`.

5. Stop the local server using `Ctrl + C`.

## Technologies Used
- HTML5
- CSS3
- Table-based email layout
- Inline CSS styling
- Responsive media queries

## Responsive Testing
The newsletter was tested in Google Chrome and Microsoft Edge at:

- 320px
- 375px
- 480px
- 600px
- 800px
- 1440px

All six viewport widths passed according to the recorded browser tests.

## Link and Asset Testing
- All five local resource links were tested successfully.
- Logo, hero image, and all three resource images loaded successfully.

## Email Client Compatibility
Gmail, Outlook, and Apple Mail have not been tested in this project. Browser testing should not be considered a substitute for email-client testing.

## Testing Records
Refer to:
- `Email_QA_Matrix.csv`
- `Compatibility_Report.csv`
- `screenshots/`
