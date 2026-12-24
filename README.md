# WhatsApp Customer Complaint Reply Drafter

A focused web application that helps businesses create calm, professional, and empathetic replies to customer complaints received through WhatsApp.

The application generates tailored response drafts using either Google Gemini or a built-in offline reply engine. It supports business branding, configurable contact details, custom response examples, and clear validation for setup and user input.

## Key Features

- **Professional complaint responses**: Produces empathetic, concise replies that acknowledge concerns without assigning blame.
- **Business customization**: Applies your business name, manager name, support email, and support phone number.
- **Flexible AI configuration**: Supports Google Gemini API integration with an offline fallback.
- **WhatsApp-ready output**: Returns drafts that can be reviewed and pasted directly into WhatsApp.
- **Custom response samples**: Allows businesses to guide output with their own JSON examples.
- **Clear configuration feedback**: Displays actionable messages instead of technical Python errors.
- **Automated testing**: Includes a test suite for core application behavior and validation.

## Intended Users

This application is suitable for small and medium-sized businesses that regularly handle customer concerns, including:

- Courier and delivery services
- Restaurants and food delivery businesses
- Boda boda dispatch and transport teams
- Hotels, Airbnb hosts, and short-stay property managers
- Retail, e-commerce, and support teams

## How It Works

1. A staff member enters a customer complaint.
2. The application validates the message and configured settings.
3. Gemini is used when a valid API key is configured.
4. The built-in offline engine is used when Gemini is unavailable or not configured.
5. The application presents a professional response draft for review before it is sent.

The application also includes client-side validation and a 3,000-character limit for submitted complaints.

## Requirements

### Local Installation

- Windows
- Python 3.9 or newer
- Internet access when using Gemini
- A modern web browser

### Cloud Deployment

The repository includes deployment configuration for platforms such as Render:

- `Procfile`
- `render.yaml`
- `.env.example`
- `config.env.example`

## Quick Start — Windows

1. Download or clone the repository.

   ```powershell
   git clone https://github.com/branhamsimiyu8289/customer-complaint.git
   cd customer-complaint
   ```

2. Copy `config.env.example` and rename the copy to `config.env`.

3. Open `config.env` in Notepad or another text editor and complete the required values.

4. Double-click `run.bat`.

5. Open `http://127.0.0.1:5000` if the browser does not open automatically.

No Python or HTML editing is required for normal client use.

## Configuration

### Core Settings

| Setting | Description |
| :--- | :--- |
| `BUSINESS_NAME` | The business name included in generated replies |
| `MANAGER_NAME` | The manager or team name used as a sign-off |
| `SUPPORT_EMAIL` | Customer support email address |
| `SUPPORT_PHONE` | Customer support telephone number |
| `GEMINI_API_KEY` | Optional Google Gemini API key |
| `PORT` | Local server port, for example `5000` |
| `SAMPLES_FILE` | Optional path to a custom JSON response examples file |

Example:

```dotenv
BUSINESS_NAME=Example Business
MANAGER_NAME=Customer Support Team
SUPPORT_EMAIL=support@example.co.ke
SUPPORT_PHONE=+254700000000
GEMINI_API_KEY=
PORT=5000
SAMPLES_FILE=
```

Leave `GEMINI_API_KEY` blank to use the built-in offline reply engine.

### Custom Examples

Set `SAMPLES_FILE` to the path of a JSON file containing approved response examples. If the file is missing or invalid, the application provides a clear setup message or falls back to the built-in examples.

## Running for Development

Create a virtual environment and install dependencies:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Start the application:

```powershell
python app.py
```

Then open `http://127.0.0.1:5000`.

## Automated Tests

Run the test suite from the project directory:

```powershell
python test_app.py
```

The tests cover configuration, validation, response generation, fallback behavior, and the web application’s core routes.

## Error Handling

The application is designed to present actionable messages instead of exposing technical tracebacks.

| Situation | Behavior |
| :--- | :--- |
| Invalid support email | Requests an address in a valid format or permits the field to remain blank |
| Missing samples file | Reports the configured path and provides fallback guidance |
| Invalid port | Requires a whole-number port between `1` and `65535` |
| Port already in use | Advises closing the existing process or selecting another port |
| Rejected Gemini API key | Falls back to the built-in offline reply engine |
| Empty complaint | Requests a complaint before generating a reply |
| Oversized complaint | Reports the limit and asks the user to shorten the message |

## Cloud Deployment

For deployment on Render or a similar platform:

1. Connect the GitHub repository to the hosting platform.
2. Configure environment variables using the names listed above.
3. Set `GEMINI_API_KEY` only when Gemini integration is required.
4. Deploy using `render.yaml` or the project’s `Procfile` configuration.
5. Test the deployment after adding the public URL to browser and application settings.

## Privacy and Operational Notes

- Review every generated draft before sending it.
- Do not submit passwords, payment credentials, or unnecessary personal data.
- If Gemini is enabled, complaint text may be processed by Google's API under the applicable API terms and account settings.
- A local API key may incur usage charges outside the applicable free-tier allowance.
- The offline engine requires no API key and does not depend on a Gemini API request.

## Repository Structure

| Path | Purpose |
| :--- | :--- |
| `app.py` | Main Flask application |
| `config.py` | Configuration loading and validation |
| `templates/` | Web interface templates |
| `config.env.example` | Example local configuration |
| `.env.example` | Example environment variables |
| `samples.json` | Built-in response examples |
| `test_app.py` | Automated test suite |
| `run.bat` | Windows local launcher |
| `render.yaml` | Render deployment configuration |
| `Procfile` | Hosting process configuration |

## License

Add your preferred license details here before distributing the project publicly.

## Author

Branham Simiyu 
