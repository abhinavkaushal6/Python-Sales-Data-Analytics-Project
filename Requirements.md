# Requirements

This document lists the software, Python libraries, database setup, and project files required to run the **Python Sales Data Analytics Project**.

## System Requirements

- Python 3.10 or later
- MySQL 8.0 or later
- Jupyter Notebook or JupyterLab
- Git
- A local machine capable of running pandas, matplotlib, seaborn, and Prophet

## Python Libraries

Install the following Python packages:

```bash
pip install pandas numpy matplotlib seaborn pymysql python-dotenv prophet scikit-learn jupyter
```

## Suggested `requirements.txt`

```txt
pandas
numpy
matplotlib
seaborn
pymysql
python-dotenv
prophet
scikit-learn
jupyter
```

## Database Requirements

- MySQL server installed and running
- A database created for the project, for example `miniproject`
- Permission to create tables and insert data

## Environment Variables

Create a `.env` file in the project root with your MySQL credentials:

```env
HOST=localhost
PORT=3306
USER=your_mysql_user
PASSWORD=your_mysql_password
DATABASE=miniproject
```

## Optional Tools

These are helpful but not mandatory:

- VS Code
- MySQL Workbench
- Anaconda
- GitHub Desktop

## Installation Steps

1. Clone the repository.
2. Install Python dependencies using `requirements.txt`.
3. Set up MySQL and create the database.
4. Add your `.env` file.
5. Open the notebook and run the cells in sequence.
