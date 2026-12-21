# ASDA - 990 Tax Form Search Engine

ASDA is a local prototype for exploring publicly available financial data for U.S. tax-exempt organizations. It uses the ProPublica Nonprofit Explorer API to search organizations by city and state and filter results by annual revenue ranges.

This project was created during a hackathon.

![Example of Website](Example1.png "Title")

## Features

- Search nonprofit organizations by city and state
- Filter search results by annual gross and net revenue ranges
- Display the organization name, EIN, city, state, and available revenue amounts
- Return up to 15 matching organizations for a search
- Use live ProPublica/IRS data with no local database required
- Include a small example dataset for inspecting the ProPublica API response format

## How It Works

1. The browser collects city, state, annual gross revenue, and annual net revenue values.
2. jQuery sends the form values to the Flask `/handle_search` endpoint.
3. Flask calls the ProPublica Nonprofit Explorer search API.
4. The application retrieves organization details for each search result.
5. Revenue values are compared against the requested ranges.
6. Flask returns formatted HTML, which is inserted into the current page.

## Architecture

```text
Browser
  |
  |  HTTP POST /handle_search
  v
Flask application (app.py)
  |
  |  search request
  v
ProPublica Nonprofit Explorer API v2
  |
  |  organization and filing JSON
  v
Flask response formatting
  |
  v
jQuery updates #server-response in the browser
```

### Main Components

| Component | Responsibility |
| --- | --- |
| `app.py` | Flask routes, API calls, data extraction, filtering, and result formatting |
| `template/index.html` | Search form and jQuery AJAX request |
| `static/styles.css` | Styling for the page and form |
| `Examples/example.json` | Sample ProPublica organization and filing response |
| `Examples/extract.py` | Example script for reading fields from `example.json` |
| `completeEIN.csv` | EIN reference data |
| `output.txt` | Generated or reference output data |
| `Example1.png` | Existing screenshot of the application |

## API Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/` | Serves `template/index.html` |
| `POST` | `/handle_search` | Accepts form fields and returns formatted organization results |

The application uses:

- `https://projects.propublica.org/nonprofits/api/v2/search.json`
- `https://projects.propublica.org/nonprofits/api/v2/organizations/{ein}.json`

## Prerequisites

- Python 3
- Internet access
- A browser

This project requires the following Python packages:

- Flask
- Requests

There is currently no dependency manifest or lockfile in the repository.

## Getting Started

From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install flask requests
flask --app app run
```

Open `http://127.0.0.1:5000` in a browser.

Alternatively, run the application directly:

```bash
python3 app.py
```

## Using the Search

Enter any combination of the supported fields:

| Field | Example | Format |
| --- | --- | --- |
| City | `Phoenix` | City name |
| State | `AZ` | U.S. state abbreviation |
| Annual gross revenue | `100000,500000` | `minimum,maximum` |
| Annual net revenue | `50000,250000` | `minimum,maximum` |

Leave a revenue field blank to apply no revenue filter for that field. Press **Search** to submit the form.

## Example API Data

To inspect the bundled example response:

```bash
cd Examples
python3 extract.py
```

The script reads `example.json` and prints the organization city, NTEE code, and latest filed total revenue.

## Project Notes

- The application is a prototype and makes live API requests during each search.
- Results are limited to 15 organizations.
- The HTML template expects `static/style.css`, but its current stylesheet link is `static/styles.css`. The server may not load the stylesheet unless the link or filename is aligned.
- Search behavior depends on fields and filing information available from ProPublica and the IRS.
- No API key is currently required by the endpoint used in this project.

## Data Source

Organization and filing data is provided by the [ProPublica Nonprofit Explorer](https://projects.propublica.org/nonprofits/) and the underlying IRS exempt organization datasets. Availability and values can change as source data is updated.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
