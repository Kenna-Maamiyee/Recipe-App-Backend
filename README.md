# Recipe App Backend API

This is the backend service for the Full Stack Recipe Mobile Application, built with **Node.js**, **Express**, and **PostgreSQL** (via **Neon**), using **Drizzle ORM** for database interactions.

## 🚀 Features

- **RESTful API:** Endpoints to manage and interact with recipe favorites.
- **Database Management:** Uses **Drizzle ORM** for efficient schema management and SQL generation.
- **Cloud PostgreSQL:** Powered by **Neon** for scalable, cloud-native database hosting.
- **Deployment:** Fully deployed on **Render** with **Cron Jobs** configured to keep the free-tier service active.

## 🛠 Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** PostgreSQL (Neon)
- **ORM:** Drizzle ORM
- **Deployment:** Render
- **Utilities:** `node-cron` for automated health checks

## ⚙️ Prerequisites

- Node.js installed on your local machine.
- A **Neon** account for the database.
- A **Render** account for deployment.

## 📦 Installation

1. Clone the repository:
   bash
   git clone <your-repository-url>
   
2. Navigate to the backend folder:
   bash
   cd backend
   
3. Install dependencies:
   bash
   npm install
   
4. Create a `.env` file and add your environment variables:
   env
   DATABASE_URL=your_neon_database_connection_string
   PORT=5001
   NODE_ENV=development
   

## 🏃 Running the Project

- **Development:** 
  bash
  npm run dev
  
- **Database Migrations:**
  bash
  npx drizzle-kit generate
  npx drizzle-kit migrate
  

## 🌐 Deployment

This project is configured for deployment on **Render**. 
- Ensure the **Build Command** is set to `npm install`.
- Ensure the **Start Command** is set to `node server.js`.
- The project includes a `cron.js` file to perform periodic health checks, preventing the Render service from spinning down due to inactivity.


