# Multi-Cloud ELT Portfolio

## 🌟 Project Overview
A focused proof-of-concept demonstrating API connectivity across three fundamentally different data systems. This portfolio showcases the ability to establish secure connections, authenticate, and interact with multiple cloud platforms using their native APIs - all structured in a clean, professional directory layout.

## 🎯 What This Demonstrates
✅ **Multi-Platform API Integration**: Snowflake, Google BigQuery, SQL Server  
✅ **Diverse Authentication Methods**: Three distinct credentialing approaches  
✅ **Clean Project Structure**: Organized notebooks directory  
✅ **Production-Ready Setup**: Environment variables, dependency management  
✅ **Modern Data Stack**: Traditional databases + Cloud platforms + AI capabilities  

## 📁 Professional Project Structure

```
Multi_Cloud_ELT_Portfolio/
├── notebooks/                                          # All interactive demonstrations
│   ├── 00_Connection_and_Environment_Check.ipynb      # Snowflake connectivity
│   ├── 01_BigQuery_Connect_and_Environment_Check.ipynb # Google BigQuery connectivity  
│   ├── 02_SQLServer_Connection_and_Environment_Check.ipynb # SQL Server connectivity
│   └── 03_RAG_Testing.ipynb                           # Snowflake Cortex RAG system
├── requirements.txt                                    # Python dependencies
├── .env.example                                        # Environment template
├── .gitignore                                          # Git ignore rules
└── README.md                                           # This file
```

## 🚀 Quick Setup (2 Minutes)

### 1. Installation

```bash
# Create virtual environment
python -m venv .venv

# Activate (Windows)
.venv\Scripts\activate

# Activate (Mac/Linux)
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 2. Configuration

```bash
# Copy environment template
cp .env.example .env

# Edit .env with your credentials
# Add: Snowflake, BigQuery, and SQL Server credentials
```

### 3. Run

```bash
# Launch Jupyter
jupyter notebook

# Navigate to notebooks/ directory
# Execute notebooks in numbered order: 00 → 01 → 02 → 03
```

## 📓 Notebook Walkthrough

### **00 - Snowflake Connection & Environment Check**
- Environment variable validation  
- Snowflake database connection
- Schema exploration in `EMPLOYMENT_DW.LANDING`
- Data profiling of `tblEmployeeInformation`

### **01 - BigQuery Connectivity**
- Service account JSON authentication
- Querying public baseball dataset
- Result processing with pandas
- Cross-cloud data handling demonstration

### **02 - SQL Server Integration**
- ODBC driver configuration
- Windows Integrated Authentication
- Legacy system data extraction
- Control table (`ELT_CONTROL`) inspection

### **03 - RAG System Implementation**
- Snowflake Cortex vector search
- Document retrieval and similarity scoring
- LLM-powered question answering
- Real-world RAG workflow demonstration

## 🔧 Technical Implementation

### Authentication Matrix
| Platform | Method | Library |
|----------|--------|---------|
| **Snowflake** | Username/Password + RBAC | `snowflake-connector-python` |
| **BigQuery** | Service Account JSON | `google-cloud-bigquery` |
| **SQL Server** | Windows Auth (Trusted) | `pyodbc` |

### Data Handling
- **Pandas** for data manipulation
- **Environment variables** for security
- **Jupyter notebooks** for reproducibility
- **Organized structure** for maintainability

## 📋 Dependencies

```txt
# Core Data Libraries
pandas==2.3.3
numpy==2.4.0

# Snowflake Connectivity
snowflake-connector-python==4.1.1

# BigQuery Connectivity  
google-cloud-bigquery==3.25.0
google-cloud-core==2.4.1
google-auth==2.36.0

# SQL Server Connectivity
pyodbc

# Environment Management
python-dotenv==1.2.1

# Notebook Support
ipykernel==6.29.5
```

## 🔒 Security & Best Practices
- **Zero hardcoded credentials** - All via `.env`
- **Different auth per platform** - Appropriate security for each
- **Git hygiene** - `.gitignore` excludes sensitive files
- **Virtual environment** - Dependency isolation
- **Structured notebooks** - Clear, documented workflows

## 🎓 Skills Demonstrated
- Multi-cloud data platform integration
- Secure credential management
- API authentication across diverse systems
- Modern data engineering tooling
- RAG (Retrieval-Augmented Generation) implementation
- Professional project organization

## 📝 Notes
This is a portfolio demonstration project focused on connectivity and authentication patterns. The employment data used is synthetic and for demonstration purposes only.

## 📧 Contact
Stephen Stephan  
[LinkedIn](https://www.linkedin.com/in/stephenstephan/)  
Jacksonville, FL

---

**Last Updated**: December 2025