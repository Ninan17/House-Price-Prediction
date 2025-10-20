# House Price Predictor

A simple web application to predict house prices using machine learning, built with **Flask** and **scikit-learn**.

---

## Features

- Reads housing data from a CSV file.
- Predicts house prices based on user input from a frontend form.
- Interactive and easy-to-use web interface.
- Uses a saved machine learning model with `pickle`.

---

## Technologies Used

- **Flask** – Backend web framework for Python.
- **NumPy** – For numerical computations.
- **Pandas** – To handle CSV files and data manipulation.
- **Scikit-learn** – For training and loading the house price prediction model.
- **HTML/CSS** – Frontend templates with Flask `render_template`.

---

## Installation

1. **Clone the repository:**

```bash
git clone https://github.com/yourusername/house-price-predictor.git
cd house-price-predictor
Create a virtual environment (optional but recommended):

bash
Copy code
python -m venv venv
venv\Scripts\activate      # Windows
source venv/bin/activate   # Linux/Mac
Install the dependencies:

bash
Copy code
pip install -r requirements.txt
Usage
Make sure your CSV data file (e.g., data.csv) is in the project directory.

Run the Flask app:

bash
Copy code
python main.py
Open your browser and go to:

cpp
Copy code
http://127.0.0.1:5000
Enter the required house details in the form and get the predicted price.

Project Structure
graphql
Copy code
house-price-predictor/
│
├── main.py              # Flask app & prediction logic
├── templates/           # HTML templates for frontend
│   └── index.html
├── static/              # Optional CSS/JS files
├── model.pkl            # Pre-trained ML model
├── data.csv             # Sample data for training or reference
├── requirements.txt
└── README.md