# 📦 Inventory Management System

A full-stack web application built with **ASP.NET Core MVC (.NET 9)** and **Entity Framework Core** for managing products, warehouses, suppliers and stock movements, with role-based access.

## 🛠️ Tech stack

- **Backend:** ASP.NET Core MVC (.NET 9), C#
- **Frontend:** Razor views and Bootstrap
- **ORM:** Entity Framework Core (code first, migrations)
- **Database:** SQL Server
- **Authentication:** ASP.NET Core Identity with roles (Admin, Manager)

## ✨ Features

- ✅ User registration and authentication
- ✅ Role-based authorization (Admin, Manager)
- ✅ CRUD for categories, products, product attributes, warehouses, suppliers and inventory items
- ✅ Stock-in and stock-out transactions
- ✅ Product image uploads
- ✅ Search and filtering
- ✅ Responsive UI with Bootstrap

## 🚀 Getting started

### Prerequisites

- .NET 9 SDK
- SQL Server (LocalDB or Express)
- Visual Studio 2022 or VS Code

### Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/Esmael-Mahmoud/InventoryManagementSystem.git
   cd InventoryManagementSystem
   ```

2. **Add the connection string.** The app reads `ConnectionStrings:cs`. Set it with User Secrets:

   ```bash
   cd InventoryManagementSystem
   dotnet user-secrets init
   dotnet user-secrets set "ConnectionStrings:cs" "Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=InventoryDb;Integrated Security=True;Trust Server Certificate=True"
   cd ..
   ```

3. **Create the database and run the app**

   ```bash
   cd InventoryManagementSystem
   dotnet ef database update
   dotnet run
   ```
