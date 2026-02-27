README.md
🚀 AWS Three-Tier Architecture Project
📌 Project Title

Highly Available 3-Tier Web Application Deployment in AWS

🎯 Objective

Design and deploy a highly available, scalable, and secure three-tier architecture in AWS using:

VPC

EC2

IAM

Security Groups

Application Load Balancer

Auto Scaling Group

RDS (MySQL)

Nginx

Flask

🏗️ Architecture Overview

Your architecture must look like this:

Internet
   ↓
Application Load Balancer (Public Subnets)
   ↓
Web Tier (EC2 - Public Subnets - Auto Scaling)
   ↓
App Tier (EC2 - Private Subnets - Auto Scaling)
   ↓
Database Tier (RDS MySQL - Private Subnet)
📌 Mandatory AWS Services to Use
Layer	Service
Network	VPC
Compute	EC2
Scaling	Auto Scaling Group
Load Balancing	Application Load Balancer
Database	RDS MySQL
Security	IAM Roles + Security Groups
Monitoring	CloudWatch
🛠️ Phase 1 – Networking Setup (VPC Design)
Step 1: Create a Custom VPC

CIDR: 10.0.0.0/16

Create:

2 Public Subnets (Different AZs)

2 Private Subnets (App Tier)

2 Private Subnets (DB Tier)

Create:

Internet Gateway

NAT Gateway (for private subnet internet access)

Configure:

Route Tables correctly

💡 Hint:

Public Subnet → Route to Internet Gateway

Private Subnet → Route to NAT Gateway

🔐 Phase 2 – Security Configuration
Create Security Groups
1️⃣ Load Balancer SG

Allow HTTP (80) from 0.0.0.0/0

2️⃣ Web Tier SG

Allow HTTP from Load Balancer SG

Allow SSH from your IP

3️⃣ App Tier SG

Allow Port 5000 from Web Tier SG only

4️⃣ DB Tier SG

Allow Port 3306 from App Tier SG only

💡 Hint:

Never allow DB access from 0.0.0.0/0.

👤 Phase 3 – IAM Setup

Create IAM Role for EC2:

Attach:

AmazonEC2ReadOnlyAccess

CloudWatchAgentServerPolicy

Attach this role to your EC2 instances.

💡 Hint:

Avoid using access keys inside EC2. Always use IAM roles.

🖥️ Phase 4 – Database Setup
Create RDS MySQL

Engine: MySQL

Multi-AZ: Enabled

Public Access: Disabled

Subnet Group: DB Subnets

After creation:

Create database

Create users table

Insert sample records

💡 Hint:

Test DB connectivity from App Server using:

mysql -h <rds-endpoint> -u admin -p
⚙️ Phase 5 – App Tier Deployment

Launch EC2 in Private Subnet

Install:

sudo apt update
sudo apt install python3-pip -y
pip3 install flask flask-cors mysql-connector-python

Deploy Flask app on port 5000.

💡 Hint:

Test locally inside App Server first:

curl http://localhost:5000/health
🌐 Phase 6 – Web Tier Deployment

Launch EC2 in Public Subnet.

Install:

sudo apt install nginx -y

Deploy:

index.html

script.js

styles.css

Configure Nginx.

💡 Hint:

Frontend should call backend using private IP OR internal load balancer DNS.

⚖️ Phase 7 – Application Load Balancer

Create:

Internet-facing ALB

Target Group for Web Tier

Attach Web EC2 instances to Target Group.

💡 Hint:

Health check path:

/
📈 Phase 8 – Auto Scaling Group
Web Tier ASG

Minimum: 2

Desired: 2

Maximum: 4

App Tier ASG

Minimum: 2

Desired: 2

Maximum: 4

Use Launch Template.

💡 Hint:

Configure scaling policy based on CPU > 70%

📊 Phase 9 – Monitoring

Use:

CloudWatch Metrics

Enable Detailed Monitoring

Test scaling by generating load.

🔥 Testing Scenarios

✅ Stop one EC2 → Traffic should continue
✅ Delete one instance → ASG should recreate
✅ Simulate load → Instances should scale



This section includes:

Backend (Flask – app.py)

Frontend (HTML, JS, CSS)

Database (SQL script)

requirements.txt

Folder structure

Where to place each file

How to run everything

You can copy-paste this entire section into your project document.

📄 PAGE 2 – APPLICATION SOURCE CODE
📁 Recommended Project Structure

Students must maintain this folder structure:

three-tier-project/
│
├── backend/
│   ├── app.py
│   ├── requirements.txt
│
├── frontend/
│   ├── index.html
│   ├── script.js
│   ├── styles.css
│
└── database/
    └── commands.sql
🔹 BACKEND CODE (App Tier – Private Subnet EC2)

Navigate:

mkdir -p three-tier-project/backend
cd three-tier-project/backend
🐍 app.py

Create file:

nano app.py

Paste:

from flask import Flask, request, jsonify
from flask_cors import CORS
import mysql.connector
import os

app = Flask(__name__)
CORS(app)

# Database Configuration (Use Environment Variables)
db_config = {
    "host": os.getenv("DB_HOST"),
    "user": os.getenv("DB_USER"),
    "password": os.getenv("DB_PASSWORD"),
    "database": os.getenv("DB_NAME")
}

@app.route('/health', methods=['GET'])
def health():
    return jsonify({"status": "Backend is running"})


@app.route('/login', methods=['POST'])
def login():
    data = request.get_json()

    username = data.get("username")
    password = data.get("password")

    try:
        conn = mysql.connector.connect(**db_config)
        cursor = conn.cursor(dictionary=True)

        query = "SELECT id, username, email FROM users WHERE username=%s AND password=%s"
        cursor.execute(query, (username, password))

        user = cursor.fetchone()

        cursor.close()
        conn.close()

        if user:
            return jsonify({
                "status": "success",
                "user": user
            })
        else:
            return jsonify({
                "status": "fail",
                "message": "Invalid Credentials"
            }), 401

    except Exception as e:
        return jsonify({"error": str(e)}), 500


if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
📦 requirements.txt

Create file:

nano requirements.txt

Paste:

flask
flask-cors
mysql-connector-python
▶️ Install Dependencies
sudo apt update
sudo apt install python3-pip -y
pip3 install -r requirements.txt
🔐 Set Environment Variables (IMPORTANT)

Replace with your RDS values:

export DB_HOST="your-rds-endpoint"
export DB_USER="admin"
export DB_PASSWORD="YourPassword"
export DB_NAME="appdatabase"

Run backend:

python3 app.py
🔹 DATABASE CODE (RDS MySQL)

Navigate:

mkdir -p three-tier-project/database
cd three-tier-project/database
🗄️ commands.sql

Create file:

nano commands.sql

Paste:

CREATE DATABASE appdatabase;

USE appdatabase;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    email VARCHAR(100) NOT NULL
);

INSERT INTO users (username, password, email)
VALUES
('john_admin', 'Admin@123', 'john@cloudverse.com'),
('sara_dev', 'Dev@123', 'sara@cloudverse.com'),
('raj_user', 'User@123', 'raj@cloudverse.com');

SELECT * FROM users;
💡 Execute in MySQL
mysql -h <rds-endpoint> -u admin -p < commands.sql
🔹 FRONTEND CODE (Web Tier – Public Subnet EC2)

Install Nginx:

sudo apt update
sudo apt install nginx -y
📁 Create Folder
sudo mkdir -p /var/www/three-tier-app
cd /var/www/three-tier-app
🌐 index.html
sudo nano index.html

Paste:

<!DOCTYPE html>
<html>
<head>
    <title>CloudVerse Portal</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>

<div class="main-container">
    <div class="card">
        <h1>CloudVerse Application</h1>
        <p class="subtitle">Three-Tier Architecture Demo</p>

        <input type="text" id="username" placeholder="Enter Username">
        <input type="password" id="password" placeholder="Enter Password">

        <button onclick="login()">Sign In</button>

        <p id="response"></p>
    </div>
</div>

<script src="script.js"></script>
</body>
</html>
🎨 styles.css
sudo nano styles.css

Paste:

body {
    margin: 0;
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg, #1e3c72, #2a5298);
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}

.main-container {
    text-align: center;
}

.card {
    background: white;
    padding: 40px;
    width: 350px;
    border-radius: 15px;
    box-shadow: 0 15px 30px rgba(0,0,0,0.2);
}

h1 {
    margin-bottom: 5px;
    color: #1e3c72;
}

.subtitle {
    font-size: 14px;
    margin-bottom: 25px;
    color: gray;
}

input {
    width: 100%;
    padding: 12px;
    margin-bottom: 15px;
    border-radius: 8px;
    border: 1px solid #ddd;
}

button {
    width: 100%;
    padding: 12px;
    border: none;
    background-color: #2a5298;
    color: white;
    border-radius: 8px;
    font-size: 16px;
    cursor: pointer;
}

button:hover {
    background-color: #1e3c72;
}

#response {
    margin-top: 15px;
    font-weight: bold;
}
📜 script.js
sudo nano script.js

Paste:

function login() {

    const backendURL = "http://<APP_PRIVATE_IP>:5000/login"; 
    // Replace with:
    // - Private IP
    // OR Internal Load Balancer DNS

    const username = document.getElementById("username").value;
    const password = document.getElementById("password").value;

    fetch(backendURL, {
        method: "POST",
        headers: {
            "Content-Type": "application/json"
        },
        body: JSON.stringify({
            username: username,
            password: password
        })
    })
    .then(res => res.json())
    .then(data => {

        if (data.status === "success") {
            document.getElementById("response").innerText =
                "Welcome " + data.user.username + 
                " | Email: " + data.user.email;
        } else {
            document.getElementById("response").innerText =
                "Login Failed!";
        }
    })
    .catch(err => {
        document.getElementById("response").innerText =
            "Backend not reachable!";
    });
}
🔧 Nginx Configuration
sudo nano /etc/nginx/sites-available/three-tier-app

Paste:

server {
    listen 80;
    server_name _;

    root /var/www/three-tier-app;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

Enable:

sudo ln -s /etc/nginx/sites-available/three-tier-app /etc/nginx/sites-enabled/
sudo systemctl restart nginx
✅ Final Application Flow
User Browser
   ↓
Application Load Balancer
   ↓
Web EC2 (Nginx - HTML/JS/CSS)
   ↓
App EC2 (Flask API)
   ↓
RDS MySQL
🎯 Test Credentials
Username	Password
john_admin	Admin@123
sara_dev	Dev@123
raj_user	User@123
🏆 Expected Output

When correct credentials are entered:

Welcome john_admin | Email: john@cloudverse.com
