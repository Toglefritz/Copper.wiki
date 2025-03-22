This page outlines the Azure resources used in the **Copper** project and explains their purpose within the application architecture. Copper is a web-based tool that analyzes PCB designs and provides users with feedback, recommendations, and design validation features.

## 🔐 Azure Entra ID

**Purpose**: Authentication and identity management

Azure Entra ID (formerly Azure Active Directory) is used to authenticate users accessing the Copper app. It secures both the web front end and the Azure Function App backend by enforcing identity-based access control. All API calls from the client to backend services require a valid Entra ID token.


## 🗃️ Azure Cosmos DB

**Purpose**: Persistent storage of PCB project data

Cosmos DB is a globally distributed NoSQL database used to store project-related data such as:
- User information
- Uploaded .kicad_pcb file metadata
- Analysis results

The database is accessed through a set of secure Azure Function endpoints, ensuring modularity and scalability.


## 🤖 Azure AI Services

**Purpose**: Hosting and running the large language model (LLM) for PCB design analysis

Azure AI Services powers the intelligent analysis engine of Copper. After the user uploads a PCB design, they can request analysis, explanations, troubleshooting, or other information about the design. The Copper project uses AI services to fulfill these requests. The backend sends a structured prompt to the LLM to:
- Explain the circuit
- Detect common design issues
- Suggest improvements

The integration is performed through secure API calls managed by the Azure Function App.


## ⚙️ Azure Function App

**Purpose**: Backend logic and API endpoints

This serverless compute service hosts all backend functionality, including:
- CRUD operations on Cosmos DB documents
- Routing analysis requests to Azure AI Services
- Enforcing authentication using Entra ID tokens
- Logging telemetry data to Application Insights

Functions are lightweight, scalable, and event-driven, enabling fast and cost-effective backend operations.


## 📈 Application Insights

**Purpose**: Monitoring, logging, and diagnostics

Application Insights provides real-time telemetry and logs for both the backend and frontend components. It helps monitor:
- API response times and error rates
- User behavior and session data
- Performance bottlenecks

This data is essential for debugging and improving app performance over time.


## 🌐 Azure Static Web Apps

**Purpose**: Hosting the frontend web application

The Copper web interface is deployed via Azure Static Web Apps. This service:
- Hosts the frontend Flutter web app
- Supports automatic CI/CD from GitHub
- Includes free HTTPS and global distribution via CDN


## 🔑 Azure Key Vault

**Purpose**: Secure management of application secrets

Azure Key Vault stores sensitive configuration values such as:
- Cosmos DB connection strings
- API keys for Azure AI Services
- Function App secrets

Access to secrets is tightly controlled via Entra ID roles, ensuring secure handling of credentials throughout the application.


## 📌 Summary

| Azure Service        | Role in Copper                              |
|----------------------|---------------------------------------------|
| Azure Entra ID       | User authentication and identity management |
| Azure Cosmos DB      | PCB project data storage                    |
| Azure AI Services    | Circuit analysis using LLM                  |
| Application Insights | Monitoring and logging                      |
| Azure Static Web App | Hosting the frontend UI                     |
| Azure Key Vault      | Secure secret and key management            |

By leveraging these Azure services, Circuit Check achieves a scalable, secure, and high-performing cloud architecture.