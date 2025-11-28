# SQLite Student Database with Gemini AI

This project implements a student database management system using SQLite, enhanced with natural language query capabilities powered by Google's Gemini AI. Users can interact with the database using natural language questions, which are automatically converted to SQL queries.

## Features

- SQLite database management for student records
- Natural language to SQL query conversion using Gemini AI
- Streamlit web interface for easy interaction
- Secure environment variable management
- Real-time query execution and result display

## Technology Stack

- Python 3.x
- SQLite3
- Google Gemini AI
- Streamlit
- python-dotenv

## Database Schema

The student database contains the following structure:

```sql
CREATE TABLE STUDENT(
    NAME VARCHAR(25),
    CLASS VARCHAR(25),
    SECTION VARCHAR(25),
    MARKS INT
);
```

## Setup and Installation

1. Clone the repository
```bash
git clone https://github.com/rnt07s/SQLite
cd SQLite
```

2. Install required packages
```bash
pip install -r req.txt
```

3. Set up environment variables
Create a `.env` file in the project root and add:
```env
GOOGLE_API_KEY=your_gemini_api_key_here
```

4. Initialize the database
```bash
python "sqlite_setup (2).py"
```

5. Run the application
```bash
streamlit run app.py
```

## Usage

1. The application provides a natural language interface to query the student database
2. Simply type your question in natural language
3. The system will convert it to SQL using Gemini AI
4. Results will be displayed in a user-friendly format

Example queries:
- "Show all students in Class 10"
- "List students in Section A"
- "Display names of all students with marks above 80"

## Project Structure

- `app.py`: Main application file with Streamlit interface and Gemini AI integration
- `sqlite_setup (2).py`: Database initialization and setup script
- `req.txt`: List of Python dependencies
- `student.db`: SQLite database file
- `.env`: Environment variables (not tracked in git)

## Important Notes

- Ensure you have a valid Google Gemini AI API key
- The database is local and stored in `student.db`
- All SQL queries are executed in a secure, controlled environment

## Contributing

Feel free to fork this repository and submit pull requests. For major changes, please open an issue first to discuss what you would like to change.

## License

[MIT License](LICENSE)
