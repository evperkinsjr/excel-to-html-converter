
# Excel-to-HTML Table Converter

A browser-based utility that converts Excel spreadsheets into configurable, copyable HTML tables, reducing manual formatting and simplifying the publication of structured data on websites.

**Live application:** [https://evperkinsjr.github.io/excel-to-html-converter/](https://evperkinsjr.github.io/excel-to-html-converter/)

## Overview

Publishing spreadsheet data on websites can involve repetitive data entry, manual markup, and inconsistent formatting, particularly when working with large datasets or recurring reports.

The Excel-to-HTML Converter streamlines this workflow by transforming spreadsheet data into HTML tables with configurable formatting and presentation options.

The application processes spreadsheet data locally in the browser and uses modular JavaScript to separate file processing, HTML generation, formatting, and user interface operations.

---

## Features

- **Spreadsheet processing**: Select an Excel spreadsheet (.xlsx or .xls) and convert its first worksheet into an HTML table.
- **Live preview**: Review the generated table before copying its markup.
- **Formatting options**: Choose plain HTML, Tailwind CSS, or the U.S. Web Design System (USWDS).
- **Table dimensions**: Configure table width and maximum display height.
- **Search and sorting**: Enable optional search and sort the preview by clicking column headers.
- **HTML export**: Copy generated markup for integration into websites, content management systems, and other applications.
- **Input validation**: Check file extensions and CSS dimension inputs, with notifications for conversion errors.
- **Accessibility considerations**: Semantic table elements, captions, labeled form controls, ARIA attributes, and notification alerts.

---

## Demo Preview

<img src="./assets/excel-to-html-converter-demo.gif" alt="Excel to HTML Converter Screenshot">

> *Note: Preview sorting is powered by the USWDS library and only works within the app. Exported HTML is static unless you include your own table-sorting JavaScript.*

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/excel-to-html-converter.git
cd excel-to-html-converter
```
If you intend to maintain your own version on GitHub, fork the repository first and clone your fork instead.

### 2. Customize site-specific configurations

The repository includes analytics and feedback configurations associated with the hosted application. Remove or replace these configurations before running or deploying your own copy.

#### Google Tag Manager and Google Analytics

The `index.html` file contains two Google Tag Manager (GTM) snippets:

- A JavaScript snippet within the document's `head`.
- A `noscript` iframe immediately after the opening `body` tag.

To use your own analytics:

1. Create your own GTM container.
2. Replace both existing GTM snippets with the snippets provided by your container.
3. Configure your Google Analytics 4 (GA4) property through GTM.
4. Configure any desired event tracking.

If analytics are not required, remove both GTM snippets from `index.html`.

The spreadsheet conversion functionality does not depend on Google Tag Manager or Google Analytics.

For additional guidance:

- [Install a Google Tag Manager web container](https://support.google.com/tagmanager/answer/14847097)
- [Set up Google Analytics in Tag Manager](https://support.google.com/tagmanager/answer/9442095)

#### Conversion event tracking

The application pushes a custom event to the data layer following successful conversions.

This event is defined in `js/main.js`:

```javascript
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
    event: 'converter_used',
    theme: selectedTheme,
    search_enabled: refs.enableSearch.checked
});
```

| Property | Description |
| - | - |
| `event` | Successful conversion event identifier |
| `theme` | Selected table formatting option |
| `search_enabled` | Whether the search option was enabled |

Developers can configure their own GTM triggers and GA4 events using these properties.

The event does not include spreadsheet cell values or the uploaded filename.

#### Feedback form

The hosted application includes a feedback link associated with its product research activities.

In `index.html`, locate the element with the ID `feedback-cta`.

Replace its destination URL with your own feedback form or remove the link entirely if feedback collection is not required.

If tracking feedback link clicks, configure the corresponding trigger in your own GTM container.

### 3. Run locally

The application uses JavaScript modules and should be served through a local HTTP server rather than opened directly as a file.

**Option A: VS Code Live Server**

1. Install the Live Server extension.
2. Open the project folder.
3. Open `index.html` using Live Server.

**Option B: Python HTTP server**

From the project directory, run:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000` in your browser.

No application backend, database, or build process is required. The current implementation uses CDN-hosted dependencies, so an internet connection is required to load those resources.

## Using the Converter

1. Select an Excel spreadsheet.
2. Choose a formatting option.
3. Optionally configure the table dimensions and enable search.
4. Select **Convert to HTML**.
5. Review the generated table.
6. Copy the HTML markup and integrate it into your destination application.

### Export considerations

- The first extracted spreadsheet row becomes the table header.
- Tailwind CSS and USWDS styling require the corresponding styles in the destination application.
- Search and sorting are implemented as JavaScript interactions within the converter's preview. Copying the generated HTML does not transfer those event handlers.
- Additional JavaScript is necessary to provide interactive search or sorting in the destination application.

The converter is intended for structured tabular data rather than reproducing an entire Excel workbook's layout, formatting, or functionality.

## Project Structure

```text
excel-to-html-converter/
├── index.html
├── assets/
├── css/
│   ├── styles.css
│   └── uswds-preview.css
├── js/
│   ├── main.js
│   ├── fileReader.js
│   ├── htmlGenerator.js
│   ├── tableFormatter.js
│   ├── uiController.js
│   └── utils.js
├── samples/
├── LICENSE
└── README.md
```

### Application architecture

| Module | Responsibility |
| - | - |
| `main.js` | Coordinates conversion, application state, configuration, and rendering. |
| `fileReader.js` | Reads Excel workbooks using SheetJS. |
| `htmlGenerator.js` | Transforms spreadsheet rows into semantic HTML table elements. |
| `tableFormatter.js` | Applies the selected formatting style. |
| `uiController.js` | Connects user interface controls to application functionality. |
| `utils.js` | Provides validation, notifications, preview sorting, clipboard operations, and other utilities. |

This separation of responsibilities supports maintainability and allows individual components to be modified without redesigning the entire application.

## Data Processing and Privacy

Spreadsheet parsing and HTML generation occur locally in the browser. The converter's implementation does not upload spreadsheet files or send their contents to an application backend.

The application constructs table cells using DOM elements and text content rather than inserting spreadsheet values directly as raw HTML.

The hosted version also uses externally loaded libraries and Google Tag Manager. These external services may generate network requests independently of local spreadsheet processing.

Developers deploying their own version should review third-party dependencies and analytics configurations against their privacy and security requirements.

## Deployment

The application can be deployed using static website hosting services, including GitHub Pages, Netlify, and Vercel.

### GitHub Pages

1. Fork or push the application to your own repository.
2. Complete the site-specific configuration changes described above.
3. Navigate to **Settings > Pages**.
4. Select **Deploy from a branch**.
5. Choose your publishing branch and its root directory.
6. Save the configuration.

For further guidance, see [Configuring a publishing source for GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Technologies

- JavaScript (ES modules)
- HTML and CSS
- SheetJS
- Tailwind CSS
- U.S. Web Design System (USWDS)
- GitHub Pages

## License

This project is licensed under the MIT License. See [LICENSE](./LICENSE) for details.

## Acknowledgments

- [SheetJS](https://sheetjs.com/) — spreadsheet parsing
- [Tailwind CSS](https://tailwindcss.com/) — utility-based styling
- [U.S. Web Design System](https://designsystem.digital.gov/) — federal design system
