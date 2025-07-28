inventory_service/
├── app.py
├── requirements.txt
├── Dockerfile
├── inventory_db.sql
├── README.md
from flask import Flask, jsonify, request
import mysql.connector

app = Flask(__name__)

db_config = {
    'user': 'flask_user',
    'password': 'flask_password',
    'host': 'localhost',
    'database': 'inventory_db'
}

@app.route('/products', methods=['GET'])
def get_products():
    conn = mysql.connector.connect(**db_config)
    cursor = conn.cursor(dictionary=True)
    cursor.execute("SELECT * FROM products")
    products = cursor.fetchall()
    cursor.close()
    conn.close()
    return jsonify(products)

@app.route('/products', methods=['POST'])
def add_product():
    data = request.get_json()
    conn = mysql.connector.connect(**db_config)
    cursor = conn.cursor()
    cursor.execute("INSERT INTO products (name, stock, price) VALUES (%s, %s, %s)",
                   (data['name'], data['stock'], data['price']))
    conn.commit()
    cursor.close()
    conn.close()
    return jsonify({'message': 'Product added'}), 201

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0', port=5002)
    FROM python:3.9-slim

WORKDIR /app
COPY . /app

RUN pip install --no-cache-dir -r requirements.txt

EXPOSE 5002

ENV FLASK_APP=app.py
ENV FLASK_RUN_HOST=0.0.0.0

CMD ["flask", "run", "--port=5002"]
CREATE DATABASE IF NOT EXISTS inventory_db;
USE inventory_db;
CREATE TABLE IF NOT EXISTS products (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    stock INT,
    price FLOAT
);
# Inventory Service – Flask + MySQL + Docker

## 1. Setup

1. **Install Python 3.x** and MySQL on your machine.
2. **Install Flask and MySQL connector:**
    ```
    pip install flask mysql-connector-python
    ```
3. **Create the database and table** in MySQL using:
    ```sql
    CREATE DATABASE inventory_db;
    USE inventory_db;
    CREATE TABLE products (
        id INT AUTO_INCREMENT PRIMARY KEY,
        name VARCHAR(100),
        stock INT,
        price FLOAT
    );
    CREATE USER 'flask_user'@'localhost' IDENTIFIED BY 'flask_password';
    GRANT ALL PRIVILEGES ON inventory_db.* TO 'flask_user'@'localhost';
    FLUSH PRIVILEGES;
    ```

## 2. Running Locally

```
python app.py
```
Visit [http://localhost:5002/products](http://localhost:5002/products)

## 3. Dockerizing

Build and run:
```
docker build -t flask-inventory-app .
docker run -d -p 5002:5002 flask-inventory-app
```

## 4. Deploying on Google Cloud

- Tag and push your image to Google Container Registry.
- Create a VM on GCP, install Docker, pull, and run your image as described in your class notes.

---

## Download as ZIP

Once you upload these files to a GitHub repo, you (or anyone) can click **"Code" > "Download ZIP"** to get the working project.

Example (replace with your own repo):
[https://github.com/yourusername/inventory_service/archive/refs/heads/main.zip](https://github.com/yourusername/inventory_service/archive/refs/heads/main.zip)

---
