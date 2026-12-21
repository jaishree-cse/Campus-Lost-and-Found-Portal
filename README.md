# 🎓 Campus Lost & Found Portal

A dynamic low-code web application built using **Oracle APEX 26.1 and Oracle Database** to help students report, search, find, and claim lost belongings on campus.

## 🌐 Live Application

[**Open Campus Lost & Found Portal**](https://oracleapex.com/ords/r/jaiapex/campus-lost-found/home)

## 📌 Project Overview

Lost belongings are commonly reported through messaging groups and notice boards, making them difficult to track and search.

This application provides a centralized portal where students can report lost or found items, browse available records, and claim their belongings. Administrators can manage items and categories through a dedicated admin interface.

## ✨ Features

- 📊 Dashboard with Lost, Found, and Claimed item statistics
- 📈 Pie chart displaying items by category
- 🔍 Browse items with search and filters
- 📝 Report lost or found items
- ✏️ Create, update, and delete item records
- 📦 View item details and claim items
- 🔐 Admin page with access control
- 🗂️ Manage items and categories using Interactive Grids
- 📋 Claims History with sorting, filtering, and CSV/Excel download

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Oracle APEX 26.1 | Low-code application development |
| Oracle Database | Data storage and management |
| SQL | Table creation, queries, and data manipulation |
| PL/SQL | Application logic and database operations |

## 🗄️ Database Design

The application uses three database tables:

- **LF_ITEMS** – Stores lost and found item details, status, reporter information, and claim records.
- **LF_CATEGORIES** – Stores item categories.
- **LF_ADMINS** – Stores administrator usernames for access control.

## 📱 Application Pages

| Page | Name | Description |
|---|---|---|
| 1 | Home | Dashboard, statistics, category chart, and latest reports |
| 2 | Browse Items | Searchable and filterable item cards |
| 3 | Report Item | Create, edit, and delete item records |
| 4 | Item Details & Claim | View item information and claim items |
| 5 | Admin | Manage items and categories |
| 6 | Claims History | View claimed items and export reports |

## 🚀 Setup Instructions

1. Download or clone this repository.
2. Sign in to your Oracle APEX workspace.
3. Navigate to **SQL Workshop → SQL Scripts**.
4. Upload and run `LostFound_Setup.sql` to create the database tables and insert sample data.
5. Navigate to **App Builder → Import**.
6. Import `f19261.sql` to install the application.
7. Run the application and verify its functionality.

## 📂 Project Files

- `f19261.sql` – Oracle APEX application export
- `LostFound_Setup.sql` – Database setup and sample data
- `README.txt` – Basic project instructions
- `227003059_Jaishree(1).docx` – Project documentation

## 📸 Screenshots

Screenshots of the application dashboard, item browsing, reporting, claiming, administration, and claims history will be added here.

## 🤖 AI Usage Disclosure

AI tools were used transparently for learning, development guidance, troubleshooting, SQL assistance, and project documentation. The application was developed, configured, and tested by the student.

## 👩‍💻 Developer

**Jaishree A**

B.Tech Computer Science and Engineering – 4th Year

SASTRA Deemed to be University, SRC Campus, Kumbakonam

## 🎯 Conclusion

The Campus Lost & Found Portal demonstrates how Oracle APEX can be used to develop a database-driven web application with CRUD operations, search and filtering, claim management, reporting, and administrator access control.
