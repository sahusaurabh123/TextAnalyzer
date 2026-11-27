# TextAnalyzer

TextAnalyzer is a Django-based text utility that applies common text transformations through a simple web interface.

## Features

- Remove punctuation
- Convert text to uppercase
- Remove newline characters
- Remove extra spaces
- Process text combinations in one request

## Tech Stack

- Python
- Django
- SQLite
- HTML
- Bootstrap

## Requirements

- Python 3
- Django 3.1 or a compatible Django version

## Getting Started

1. Clone the repository:

```bash
git clone https://github.com/sahusaurabh123/TextAnalyzer.git
cd TextAnalyzer
```

2. Create and activate a virtual environment:

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

macOS/Linux:

```bash
source venv/bin/activate
```

3. Install Django:

```bash
pip install django
```

4. Run the development server:

```bash
python manage.py runserver
```

5. Open `http://127.0.0.1:8000/` in your browser.

## Usage

1. Enter text in the text area.
2. Select one or more transformations.
3. Click **Analyze Text**.
4. Review the transformed text on the results page.

## Project Structure

- `manage.py` — Django command entry point
- `textutils/` — project settings, URLs, and views
- `templates/` — HTML templates
- `db.sqlite3` — SQLite database file

## Author

Saurabh Sahu

## License

No license has been specified for this project.
