## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Python-Sales-Data-Analytics-Project.git
cd Python-Sales-Data-Analytics-Project
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Environment Setup

Create a `.env` file in the project root:

```env
HOST=localhost
PORT=3306
USER=your_mysql_user
PASSWORD=your_mysql_password
DATABASE=miniproject
```

## How to Run

1. Create the MySQL database
2. Run `schema.sql` to create tables
3. Place the dataset in the `data/` folder
4. Open the notebook:
   - `sales_data_analytics.ipynb`
5. Run the notebook cells in sequence
