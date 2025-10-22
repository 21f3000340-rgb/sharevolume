# SEC Company Common Stock Shares Outstanding Viewer

This project provides a single-file, responsive web application to view and compare the maximum and minimum common stock shares outstanding for a given company, fetched directly from the SEC EDGAR API.

## Features

-   **Dynamic Data Fetching:** Fetches `EntityCommonStockSharesOutstanding` data from the SEC EDGAR API for a specified CIK (Central Index Key).
-   **Max/Min Value Identification:** Filters data for fiscal years (`fy`) greater than 2020 and identifies the maximum and minimum shares outstanding values along with their respective fiscal years.
-   **Responsive Design:** Built with Tailwind CSS for a modern and mobile-friendly user interface.
-   **Client-Side Rendering:** Updates content dynamically without page reloads, supporting CIK changes via URL parameters.
-   **SEC User-Agent Compliance:** Adheres to SEC API guidelines by including a descriptive `User-Agent` header in API requests.

## Getting Started

To run this application, you only need to save the `index.html` file and open it in a web browser.

### Prerequisites

-   A modern web browser (e.g., Chrome, Firefox, Edge, Safari).
-   Internet access to fetch data from the SEC API (via a proxy).

### Installation

1.  Save the provided `index.html` content to a file named `index.html`.
2.  Open `index.html` in your web browser.

## Usage

Upon opening `index.html`, the application will automatically fetch and display data for Charles River Laboratories (CIK: `0001100682`).

### Viewing Data for Other Companies

To view data for a different company, you can append a `?CIK=` parameter to the URL in your browser's address bar. For example:

`index.html?CIK=0001018724`

(Note: `0001018724` is a placeholder CIK. Replace it with any valid 10-digit CIK.)

The page will automatically update with the data for the new CIK without reloading.

## Technologies Used

-   **HTML5:** Structure of the web page.
-   **Tailwind CSS:** For styling and responsive design.
-   **JavaScript (ES6+):** For data fetching, processing, and dynamic UI updates.
-   **SEC EDGAR API:** The data source for company financial information.
-   **AllOrigins Proxy:** Used to circumvent potential CORS restrictions when accessing the SEC API directly from the browser.

## Attachments

The `uid.txt` file is provided alongside this project. Its specific use case in the context of this viewer is not directly integrated but is available for any future expansion or related processes.

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.