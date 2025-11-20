# Solution-SearchPlaces

A web application that allows users to search for places (cities and countries), view the results in a table, and control the number of cities displayed. The interface includes a search box, keyboard shortcut info, paginated results, and an adjustable city count input.

## Features

- Search for places (city and country) using a search box.
- Keyboard shortcut hint for quick search access (Ctrl+/).
- Results are displayed in a table with columns for **ID**, **City**, and **Country**.
- Pagination controls for navigating result pages.
- Option to set the number of cities shown (default: 5, max: 10).

## Getting Started

### Prerequisites

- Modern web browser (Chrome, Firefox, Edge, etc.)
- No server is needed unless your `script.js` fetches data from an API (in which case, follow its instructions).

### Running Locally

1. **Clone the repository**:
    ```bash
    git clone https://github.com/Amature-Learner24/Solution-SearchPlaces.git
    cd Solution-SearchPlaces
    ```

2. **Open `searchplace.html` in your browser**:
    - Double-click the file,
    - Or right-click and open with your preferred browser.

3. **Usage**:
    - Use the search box to enter city or country names.
    - View live results in the table.
    - Adjust the number of cities to display with the input field.
    - Use the pagination controls to browse results.

### File Structure

- `searchplace.html` – main HTML file that contains the application structure.
- `main-styles.css` – styles for the layout and design.
- `script.js` – application logic and dynamic population of results (make sure this is present and properly linked).

## Customization

Customize the search logic and data source in `script.js` as needed, e.g., connect to an external API or use local data arrays.

## Keyboard Shortcuts

- **Ctrl+/**: Focus on the search box instantly.

## License

This project is intended for educational and demonstration purposes. Feel free to modify for personal or academic use.

---
