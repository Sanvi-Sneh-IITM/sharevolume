# SEC Company Shares Outstanding Viewer

This is a single-file web application that fetches "Entity Common Stock Shares Outstanding" data for a specified company (CIK) from the SEC API, filters it, and displays the maximum and minimum shares outstanding along with their corresponding fiscal years.

## Features

*   **Dynamic CIK Loading:** The application can fetch data for any 10-digit CIK provided in the URL.
*   **Data Filtering:** Only displays data for fiscal years greater than 2020 with numeric share values.
*   **Responsive Design:** Built with Tailwind CSS for a modern, responsive user interface.
*   **Client-Side Rendering:** Updates content dynamically without page reloads.

## How to Use

1.  **Open `index.html`:** Simply open the `index.html` file in your web browser. By default, it will display data for **Charles Schwab Corporation (CIK: 0000316709)**.

2.  **Load Data for a Different Company:** To view data for another company, append a `?CIK=` query parameter to the URL with a 10-digit CIK.

    **Example:**
    To view data for Apple Inc. (CIK: 0000320193), open your browser to:
    `file:///path/to/your/index.html?CIK=0000320193`
    (Replace `/path/to/your/` with the actual path where you saved `index.html`).

    *Note: The CIK must be exactly 10 digits.*

## Technical Details

### Data Source

The application fetches data from the SEC's XBRL API:
`https://data.sec.gov/api/xbrl/companyconcept/CIK{CIK}/dei/EntityCommonStockSharesOutstanding.json`

### CORS Proxy

Due to Cross-Origin Resource Sharing (CORS) restrictions when accessing the SEC API directly from a browser, a public CORS proxy is used. This application utilizes `https://api.allorigins.win/raw?url=` for this purpose.

*   **User-Agent:** When using a CORS proxy like `allorigins.win`, the `User-Agent` sent to the SEC API is typically controlled by the proxy itself, not by the client-side JavaScript. The SEC guidance requests a descriptive User-Agent, which `allorigins.win` may or may not provide. For a production-grade application, it's recommended to implement a custom backend proxy to have full control over headers, including `User-Agent`.
*   **Reliability:** Public CORS proxies can be unreliable or have rate limits. For consistent performance, a dedicated proxy solution is advised.

### Data Processing

1.  Fetches JSON data from the SEC endpoint (via proxy).
2.  Extracts `entityName`.
3.  Filters `units.shares` entries where the fiscal year (`fy`) is greater than "2020" and the value (`val`) is a number.
4.  Identifies the maximum and minimum `val` from the filtered data, along with their respective `fy`.
5.  Updates the HTML document's title, `<h1>` tag, and designated `<span>` elements with the retrieved and processed data.

## Development

The `index.html` file is a self-contained web page. No build tools are required. Tailwind CSS is included via a CDN link.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
