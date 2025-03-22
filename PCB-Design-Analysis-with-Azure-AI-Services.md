# 🔍 PCB Design Analysis with Azure AI Services

The Copper app leverages **Azure AI Services**—specifically Azure OpenAI—to analyze KiCAD PCB design files and generate insights, explanations, and recommendations for users. This document outlines how this process works internally, focusing on the role of the `DesignAnalysisService` class.

---

## 🧠 Overview

When a user uploads a `.kicad_pcb` file, the app performs the following steps:

1. **Parse the file** into a structured representation (`KiCadPCBDesign`).
2. **Generate a prompt** that combines the parsed design with a user's query.
3. **Send the prompt** to Azure OpenAI using a secure, authenticated API call.
4. **Receive a response** that contains AI-generated analysis, explanations, and recommendations.

---

## ⚙️ `DesignAnalysisService`

This service handles steps 2 through 4 of the analysis workflow.

### Key Method

```dart
Future<AnalysisResponse> analyzePCBDesign({
  required KiCadPCBDesign pcbDesign,
  required String userQuery,
})
```

This is the public method used to trigger analysis. It orchestrates prompt creation and communication with the Azure OpenAI endpoint.

## 🧾 Prompt Generation

The prompt is constructed using:

- The **user’s query or request** (e.g., “What does this circuit do?” or “Suggest improvements to this circuit design”).
- Parsed details from the **KiCAD PCB design**, such as:
  - Components
  - Nets
  - Layers
  - Design metadata

The `PromptContent.fromKiCadPCBDesign()` method is used to synthesize all of this into a structured prompt format that the LLM can interpret.

---

## 🌐 Sending the Prompt

Prompts are sent to an Azure Function that acts as a secure API endpoint for Azure OpenAI:

```
POST https://copperapp.azurewebsites.net/generatecompletion
Authorization: Bearer 
Content-Type: application/json

{
“prompt”: “”
}
```

The `DesignAnalysisService` retrieves the current bearer token from the `AuthenticationService` and includes it in the request headers for authentication.

---

## 📥 Receiving the Response

Azure OpenAI returns a text-based response that may include:

- Functional explanations of the circuit
- Identified issues or risks
- Suggested improvements or optimizations
- Clarifications based on specific user queries

This response is wrapped in an `AnalysisResponse` object and returned to the app for display or further use.

---

## 🔐 Security

All requests to Azure OpenAI are protected by **Azure Entra ID** (formerly Azure AD). If no token is available, the request is aborted to prevent unauthenticated access.

---

## 📌 Summary

| Feature                   | Description |
|---------------------------|-------------|
| AI Provider               | Azure OpenAI via Azure AI Services |
| Endpoint Hosting          | Azure Function App |
| Authenticated With        | Azure Entra ID |
| Prompt Components         | User query + KiCAD design details |
| Response Output           | Explanations, recommendations, and analysis |

---

Azure AI Services provides intelligent analysis the design iteration workflow.