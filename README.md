📚 Product Management System (C# WinForms)

This project is a Windows Forms (WinForms) application developed with C#, designed to manage products with basic CRUD operations (Create, Read, Update, Delete).

🚀 Features
📋 List all products
➕ Add new product
🗑️ Delete product
🔄 Update product information
📊 Display statistics:
Total product count
Most expensive product
Total category count
🖥️ User Interface

The application includes:

Input fields for:
Product ID
Product Name
Price
Stock
Category

Action buttons:
List
Add
Delete
Update
DataGridView to display product list
Summary section for analytics


🏗️ Project Structure
CSharpEgitimKampi501/
│
├── Dtos/                  # Data Transfer Objects
├── Repositories/          # Repository Pattern implementation
│   ├── IProductRepository.cs
│   └── ProductRepository.cs
│
├── Form1.cs               # Main UI logic
├── Form1.Designer.cs      # UI design
├── Program.cs             # Entry point
├── App.config             # Configuration file
└── packages.config        # NuGet packages
🧠 Architecture

The project follows a Repository Pattern approach:

Separation of concerns
Scalable and maintainable structure
Clean data access layer
🛠️ Technologies Used
C#
.NET Framework (WinForms)
SQL (Database operations)
Dapper (Micro ORM)
Repository Design Pattern

<img width="1027" height="611" alt="image" src="https://github.com/user-attachments/assets/8fe0eb9a-d307-4a4a-be88-eba3fad3fc46" />
