# Rent App 🏠

A full-stack rental application built with **ASP.NET Core (.NET)** and **React.js** that allows users to list, browse, and rent houses easily.

## Features ✨
- Property listings with images and details  
- Search & filter by location, price, or type  
- Tenants can send proposals, landlords can accept/reject  
- Save favorite properties  
- Real-time chat using SignalR  
- Authentication & Authorization  
- Clean backend code with Repository Pattern & Unit of Work  

## Tech Stack 🛠
- **ASP.NET Core (.NET)**  
- **React.js**  
- **SQL Server**  
- **SignalR**  
- **Entity Framework Core**  

## How to Run 🚀

### 1. Clone the repository
```bash
git clone https://github.com/username/repository.git
cd repository

### 2. Setup the Backend (ASP.NET Core)
cd Backend
dotnet restore
dotnet ef database update   # Apply migrations
dotnet run

Backend will run on: https://localhost:5001

###3. Setup the Frontend (React.js)
cd ../Frontend
npm install
npm start

Frontend will run on: http://localhost:3000

###4. Configure Database
Update appsettings.json in Backend with your SQL Server connection string:
"ConnectionStrings": {
  "DefaultConnection": "Server=.;Database=RentAppDB;Trusted_Connection=True;TrustServerCertificate=True;"}

  

#   . Features Usage 🎉

# Tenants → browse, save, and apply for properties

# Landlords → create listings, accept/reject proposals

# Real-time chat → powered by SignalR


