# Sales Summary Application

This is a single-page web application built with vanilla HTML, CSS, and JavaScript. It's designed to fetch sales data from an embedded CSV file, calculate the total sales, and display the result on a clean, responsive interface powered by Bootstrap 5.

## Features

*   **Client-Side Data Processing:** All data parsing and calculation are performed directly in the browser using JavaScript.
*   **Embedded Data:** Sales data is provided via a Data URI embedded directly within the HTML, eliminating the need for a server.
*   **Sales Summation:** Automatically sums the 'sales' column from the CSV data.
*   **Responsive Design:** Utilizes Bootstrap 5 for a mobile-first, responsive, and professional user interface.
*   **Loading & Error States:** Provides clear feedback to the user during data loading and in case of processing errors.
*   **Vanilla Stack:** Built purely with HTML, CSS, and JavaScript, with no build tools or complex frameworks.

## Setup and Usage

This application is designed for simplicity and requires no special setup or server.

1.  **Clone the repository (or copy the files):**
    ```bash
    git clone <repository-url>
    cd sales-summary-app
    ```
2.  **Open `index.html`:**
    Simply open the `index.html` file in your preferred web browser.

The application will automatically load, process the embedded sales data, and display the total sales.

## File Structure

```
.
├── index.html
├── README.md
└── LICENSE
```

*   `index.html`: The core of the application, containing all HTML structure, CSS styling, and JavaScript logic.
*   `README.md`: This documentation file.
*   `LICENSE`: The MIT License for the project.

## Technologies Used

*   **HTML5:** For structuring the web page content.
*   **CSS3:** For styling, including custom styles and Bootstrap's utility classes.
*   **JavaScript (ES6+):** For all client-side logic, data parsing, and DOM manipulation.
*   **Bootstrap 5:** Loaded via CDN for responsive design and pre-built UI components.

## Data Source

The sales data is embedded directly in `index.html` as a `data:text/csv;base64,...` URI. The application decodes this base64 string and parses the CSV content to extract and sum the sales figures.

## License

This project is open-sourced under the MIT License. See the `LICENSE` file for more details.

---
**Note:** This application is a demonstration of client-side data processing and front-end development best practices.