# 🔮 QueryGenie

### AI-Powered Natural Language to SQL Assistant

QueryGenie is a Generative AI application that transforms natural language questions into SQL queries using Google Gemini. It provides an interactive interface for exploring structured data without requiring users to write complex SQL statements.

## 🚀 Features

- Natural language to SQL conversion
- Google Gemini AI integration
- Interactive Streamlit interface
- Real-time database querying
- SQLite database integration
- Read-only database connections
- Environment-based API key management
- Error handling
- Fictional sample dataset

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| Google Gemini | AI-powered SQL generation |
| Streamlit | Interactive user interface |
| SQLite | Database management |
| Python-dotenv | Environment configuration |
| Git and GitHub | Version control |

## 📂 Project Structure

```text
QueryGenie/
├── app.py
├── sql.py
├── student.db
├── requirements.txt
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
```

## ⚙️ Installation

1. Clone this repository.
2. Navigate to the project directory.
3. Create and activate a Python virtual environment.
4. Install the required dependencies:

```bash
pip install -r requirements.txt
```

5. Create a `.env` file using `.env.example` and configure your Google Gemini API key.

6. Generate the sample database:

```bash
python sql.py
```

7. Run the application:

```bash
streamlit run app.py
```

## 💡 Example Queries

- How many students are in the database?
- Which student has the highest marks?
- What is the average mark of all students?
- Show students who scored above 90.
- How many students are studying Data Science?

## 🌍 Use Cases

- Business intelligence
- Data exploration
- Educational SQL assistants
- Database reporting
- Natural language analytics

## 🔮 Future Enhancements

- Multiple database support
- Interactive data visualization
- SQL query validation
- CSV file integration
- Query history
- Automated testing

## 📜 License

QueryGenie is a customized adaptation of an existing MIT-licensed Text-to-SQL application. The original copyright and licence notice are retained in the LICENSE file.