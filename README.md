# Engram

Engram is an academic planning app that organizes assignments and deadlines into personalized study schedules based on students' workloads, availability, and learning techniques.

This application is currently in active development. 

## Tech Stack

* **HTML/CSS/JavaScript:** Frontend.
* **Node.js:** Runtime environment for the server.
* **Express:** Web server and routing for the server layer.
* **MongoDB:** Database for the server layer.

<img width="1247" height="1027" alt="Screenshot 2026-11-09 at 1 01 56 PM" src="https://github.com/user-attachments/assets/804373b1-61ca-4df7-8ddb-7328d015d138" />

## View on website:

https://engram-ev44.onrender.com
  
## How to run locally

## Installation 

1. **Clone the repository:**

```bash
git clone https://github.com/desithomas/Engram.git
cd Engram
```

2. **Install the dependencies:**
```bash
npm install
```

3. **Create your .env file:**
* Create a .env file at the root with the following keys: Please note that you will have to supply your own credentials when running locally.
```bash
- MONGODB_URI=mongodb+srv://<username>:<password>@<cluster-url>/<database-name>
- SESSION_SECRET=replace-this-with-a-long-random-secret
- PORT=8080
```

4. **Start the application:**
```bash
npm start
```
5. **Local browser view:**
* Go to http://localhost:8080 in your browser.

Viola! You are now running Engram locally.
