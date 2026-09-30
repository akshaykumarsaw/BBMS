# 🩸 Blood Bank Management System (BBMS)

[![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.7.2-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/download/dotnet-framework/net472)
[![C#](https://img.shields.io/badge/C%23-7.3%2B-239120?logo=c-sharp&logoColor=white)](https://docs.microsoft.com/en-us/dotnet/csharp/)
[![Windows Forms](https://img.shields.io/badge/UI-Windows%20Forms%20%7C%20Guna%20UI2-0078D7?logo=windows&logoColor=white)](https://gunai.org/)
[![Database](https://img.shields.io/badge/Database-Microsoft%20SQL%20Server-CC292B?logo=microsoft-sql-server&logoColor=white)](https://www.microsoft.com/sql-server)
[![Architecture](https://img.shields.io/badge/Architecture-3--Tier-orange)](#-system-architecture)

> **An enterprise-grade, desktop blood bank automation suite** designed for hospitals, blood donation centers, and transfusion clinics. BBMS streamlines end-to-end blood bank logistics—from donor screening and safe blood collection to real-time compatibility matching, inventory monitoring, and recipient transfusion tracking.

---

## 🌟 Why BBMS?

Managing a blood bank demands precision, speed, and safety. A single delay or error in blood typing and availability can cost lives. 

**BBMS bridges this gap with:**
* 🎯 **Smart Blood Compatibility Engine:** Automatically pairs patient transfusion requests with compatible donor blood units (ABO & Rh factor) in milliseconds.
* 📦 **Strict Inventory Control:** Tracks each unit through testing, quarantines untested/unsafe blood, and alerts staff before expiration dates.
* 📊 **Executive Dashboard:** Live charts visualize inventory levels, blood type distribution, donation trends, and donor-to-patient ratios at a glance.
* 🛡️ **Role-Based Security:** Secure authentication, granular employee permissions, and audited access controls protect sensitive medical records.
* 🎨 **Modern, Intuitive Interface:** Built with the Guna UI2 Framework for a sleek, responsive, and card-based user experience.

---

## 📸 Screenshots Showcase

<div align="center">

### 1. Modern Dashboard & Analytics
*Real-time stock indicators, donation trends, and critical blood availability metrics.*
![Dashboard](screenshots/Dashboard.png)

### 2. Blood Compatibility Matching
*Instant automated search for matching compatible units based on recipient requirements.*
![Find Match](screenshots/FindAMatch.png)
![Match Found](screenshots/MatchFound.png)

### 3. Donor Management & Donation Process
*Multi-step donor registration, health screening checks, and streamlined donation logging.*
![Manage Donors](screenshots/ManageDonors.png)
![Donation Process](screenshots/Donate.png)
![Donation Verification](screenshots/Donate2.png)

### 4. Detailed Blood Unit Information Card
*Comprehensive unit status, expiration dates, donation origin, and medical test clearance.*
![Blood Unit Card](screenshots/BloodUnitCard.png)

### 5. Secure Authentication
*Role-based access gateway for healthcare personnel.*
![Login Form](screenshots/Login.png)

</div>

---

## ⚡ Core Modules & Features

| Module | Key Capabilities |
| :--- | :--- |
| **📊 Dashboard & Metrics** | Real-time overview of current blood stock, low-inventory alerts, donor vs. patient ratios, and daily operation summaries. |
| **🧑‍🤝‍🧑 Donor Management** | Register donors, review medical history, track donation frequency, and enforce mandatory wait periods between donations. |
| **💉 Blood Donation & Intake** | Record new donations, generate unique barcodes/IDs, and catalog blood units directly into the intake pipeline. |
| **🔬 Testing & Quality Control** | Record lab test results (HIV, Hepatitis, Syphilis, Malaria) and prevent any unverified unit from entering active stock. |
| **🏥 Patient Records** | Manage transfusion recipients, track attending physicians, hospital wards, and historical transfusion records. |
| **🔄 Transfusion & Matching** | Fast automated compatibility search, manual override options, and verified unit reservation for emergencies. |
| **👥 Staff & Permissions** | Manage employee profiles, assign administrative or operator roles, and track system activities. |

---

## 🏗️ System Architecture

BBMS is engineered following the **Three-Tier Architecture pattern**, ensuring clean separation of concerns, maintainability, and enterprise reliability:

```mermaid
graph TD
    subgraph PresentationLayer["1. Presentation Layer (BBMS)"]
        UI["Windows Forms + Guna UI2"]
        Forms["Dashboard, Donors, Transfusions, Patients, Reports"]
    end

    subgraph BusinessLayer["2. Business Logic Layer (BBMS-Business)"]
        BLL["Business Rules & Compatibility Engine"]
        clsDonor["clsDonor & clsDonation"]
        clsBloodStock["clsBloodStock & clsTesting"]
        clsTransfusion["clsTransfusion & clsPatient"]
    end

    subgraph DataLayer["3. Data Access Layer (BBMS-Data)"]
        DAL["clsEmployeeData, clsBloodStockData, clsPatientData"]
        Settings["clsDataAccessSettings Connection String"]
    end

    subgraph DatabaseLayer["Database Storage"]
        SQL[("Microsoft SQL Server<br/>BBMS Database")]
    end

    PresentationLayer --> BusinessLayer
    BusinessLayer --> DataLayer
    DataLayer --> DatabaseLayer
```

---

## 💻 Tech Stack & Prerequisites

### System Requirements
* **Operating System:** Windows 10, Windows 11, or Windows Server
* **Development IDE:** Visual Studio 2019 or Visual Studio 2022 (Community, Professional, or Enterprise)
* **.NET Workload:** *.NET desktop development* workload enabled in Visual Studio (.NET Framework 4.7.2)
* **Database Engine:** Microsoft SQL Server 2014 or later (including SQL Server Express)
* **Database Tool:** SQL Server Management Studio (SSMS) or Azure Data Studio

---

## 🚀 Step-by-Step Setup & Installation

Follow these 5 simple steps to get BBMS running on your PC in minutes:

### Step 1: Clone the Repository
Open PowerShell, Command Prompt, or Git Bash and run:
```bash
git clone https://github.com/akshaykumarsaw/BBMS.git
cd bbms
```

---

### Step 2: Restore the SQL Server Database

The project repository includes a complete database backup file (`BBMS.bak`) containing all required tables, relationships, and seed data.

#### Option A: Using SQL Server Management Studio (SSMS) GUI (Recommended)
1. Open **SQL Server Management Studio (SSMS)** and connect to your SQL Server instance (e.g., `.` or `localhost` or `.\SQLEXPRESS`).
2. In the **Object Explorer**, right-click on the **Databases** folder and select **Restore Database...**
3. In the Source section:
   - Select **Device** and click the browse (`...`) button.
   - Click **Add** and navigate to your cloned repository folder.
   - Select `BBMS.bak` and click **OK**.
4. In the Destination section, ensure the Database name is set to `BBMS`.
5. Click **OK** to restore the database. You will see a prompt: *"Database 'BBMS' restored successfully."*

#### Option B: Using SQL Query in SSMS
Open a new query window in SSMS and execute (replace the file path with your local path):
```sql
RESTORE DATABASE BBMS
FROM DISK = 'C:\Users\YourUsername\Documents\Projects\bbms\BBMS.bak'
WITH REPLACE, RECOVERY;
GO
```

---

### Step 3: Configure Database Connection String

Open the file `BBMS-Data/clsDataAccessSettings.cs` in Visual Studio or any text editor:

```csharp
namespace BBMS_Data
{
    public class clsDataAccessSettings
    {
        // For Windows Authentication (Recommended for local testing):
        public static string ConnectionString = "Server=.;Database=BBMS;Integrated Security=True;";

        // OR for SQL Server Authentication (sa user):
        // public static string ConnectionString = "Server=.;Database=BBMS;User Id=sa;Password=your_password;";
    }
}
```

> 💡 **Tip:** If you are using **SQL Server Express**, set `Server=.\\SQLEXPRESS;`. If using default SQL Server, `Server=.;` or `Server=localhost;` works.

---

### Step 4: Open and Build the Solution

1. Navigate to the `BBMS/` directory and open **`BBMS.sln`** in Visual Studio.
2. Ensure package restoration is complete:
   - In Visual Studio, right-click the solution in **Solution Explorer** and click **Restore NuGet Packages**.
3. Build the solution:
   - Press **`Ctrl + Shift + B`** (or go to **Build > Build Solution**).
   - Ensure the build completes with `0 Errors`.

---

### Step 5: Run the Application!

1. Press **`F5`** (Debug) or **`Ctrl + F5`** (Run without debugging).
2. The **BBMS Login Window** will appear.
3. Sign in using your registered staff credentials to access the Dashboard.

> ℹ️ *To create or inspect employee accounts, check the `Employees` table in the restored `BBMS` database or log in using your configured employee credentials.*

---

## 📁 Project Structure

```text
bbms/
├── BBMS/                            # Presentation Layer (Windows Forms & Controls)
│   ├── BBMS.sln                     # Visual Studio Solution File
│   ├── BloodStock/                  # Inventory & Testing Forms
│   ├── Controls/                    # Reusable Custom UI Components (Cards, Pickers)
│   ├── Dashboard/                   # Dashboard & Analytics Views
│   ├── Donations/                   # Donor Management & Donation Process Forms
│   ├── Employees/                   # Staff Registration & Role Management
│   ├── Patients/                    # Patient Registration & Records
│   ├── People/                      # Shared Person Information Forms
│   ├── Transfusion/                 # Compatibility Matching & Requests
│   └── frmHome.cs                   # Main Navigation Shell
├── BBMS-Business/                   # Business Logic Layer (BLL)
│   ├── clsBloodStock.cs             # Stock Rules & Expiration Verification
│   ├── clsDonor.cs                  # Donor Eligibility Rules
│   ├── clsPatient.cs                # Patient Data & Transfusion History
│   ├── clsTransfusion.cs            # ABO/Rh Compatibility Engine
│   └── clsEmployee.cs               # Authentication & Authorization Rules
├── BBMS-Data/                       # Data Access Layer (DAL)
│   ├── clsDataAccessSettings.cs     # Database Connection String Configuration
│   ├── clsBloodStockData.cs         # Stock SQL Operations
│   ├── clsDonorData.cs              # Donor SQL Operations
│   └── clsTransfusionData.cs        # Transfusion SQL Operations
├── BBMS.bak                         # Full Database Backup (SQL Server)
├── screenshots/                     # UI Screenshots for Documentation
└── README.md                        # Documentation & Setup Guide
```

---

## 🛠️ Common Troubleshooting & FAQs

<details>
<summary><b>❓ Error: "Cannot open database 'BBMS' requested by the login"</b></summary>
<p>
This occurs if the database has not been restored yet or the database name in the connection string does not match. Ensure you have restored <code>BBMS.bak</code> in SQL Server and that the database name in <code>BBMS-Data/clsDataAccessSettings.cs</code> is set to <code>BBMS</code>.
</p>
</details>

<details>
<summary><b>❓ Error: "A network-related or instance-specific error occurred while establishing a connection"</b></summary>
<p>
1. Verify that your SQL Server service is running in <code>services.msc</code> (look for <i>SQL Server (MSSQLSERVER)</i> or <i>SQL Server (SQLEXPRESS)</i>).<br/>
2. If using SQL Server Express, verify your server name is <code>Server=.\\SQLEXPRESS;</code>.
</p>
</details>

<details>
<summary><b>❓ Missing Guna.UI2 Controls or Component Errors</b></summary>
<p>
Right-click on the Solution in Visual Studio and select <b>Restore NuGet Packages</b>, then clean and rebuild the solution.
</p>
</details>

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!
1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.
