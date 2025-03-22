# Copper – PCB Design Analysis Assistant

**Copper** is a web application built with Flutter that assists engineers in analyzing PCB designs from various EDA tools (such as KiCAD). By parsing PCB design files and leveraging Azure OpenAI Services, Copper provides AI-powered insights, error detection, and optimization recommendations.

## 🔍 What is Copper?

Copper is designed to help engineers:

✅ **Identify design issues** – Detect clearance violations, incorrect trace widths, and connectivity problems.

✅ **Improve routing efficiency** – Optimize signal paths and trace layouts.

✅ **Analyze manufacturability** – Ensure the design adheres to fabrication constraints.

✅ **Enhance power & signal integrity** – Detect potential EMI issues, insufficient power planes, and impedance mismatches.

✅ Leverage AI for insights – Use LLM-powered recommendations for better PCB design decisions.

## 📁 How It Works
**1️⃣ Upload Your PCB File**
Copper supports multiple PCB file formats, starting with KiCAD’s .kicad_pcb format.
The app parses the file, extracting components, nets, layers, and design rules.

**2️⃣ Parsing & Internal Representation**
The extracted data is converted into a structured internal format that standardizes information from different EDA tools.
This allows Copper to provide consistent analysis across various PCB design file types.

**3️⃣ AI-Powered Analysis**
The internal representation is used to generate structured prompts for an LLM via Azure OpenAI Services.
AI analyzes:

🔹 Design rule compliance (DRC/ERC)

🔹 Trace width & routing optimization

🔹 Manufacturability issues

🔹 Power & signal integrity concerns

**4️⃣ Generating Reports & Recommendations**
The AI returns structured insights, which are compiled into detailed reports for the user.
These reports highlight errors, warnings, and actionable suggestions.

## 🛠 Key Features

**📡 Multi-EDA Tool Support** (Expanding Beyond KiCAD!)
Currently supports KiCad (.kicad_pcb)
Future support planned for Altium, Eagle, and other formats.

**📊 AI-Powered Insights**
Uses Azure OpenAI Services to analyze PCB layout, manufacturability, and performance.

**🚀 Easy-to-Use Web Interface**
Built with Flutter Web, ensuring a smooth and responsive user experience.

**🖥 Cloud-Powered Backend**
Utilizes Azure Functions to securely handle AI requests, keeping API keys protected.

## 🔗 Related Wiki Pages
📂 [Application Architecture](https://github.com/Toglefritz/Copper/wiki/Application-Architecture) – How Copper processes and normalizes PCB design files.

📂 [Parsing KiCad PCB Files](https://github.com/Toglefritz/Copper/wiki/Parsing-KiCAD-PCB-Design-Files) – How Copper extracts key data from KiCad’s S-Expression format.

📂 [Azure Services Overview](https://github.com/Toglefritz/Copper/wiki/Azure-Services-Overview) - How Copper integrates with various Azure services.

📂 [AI-Powered PCB Analysis](https://github.com/Toglefritz/Copper/wiki/PCB-Design-Analysis-with-Azure-AI-Services) – How Copper creates prompts for LLM-based recommendations.

📂 [Azure OpenAI & API Integration](https://github.com/your-repo/wiki/Azure-OpenAI-Integration) – How Copper sends secure AI requests using Azure Functions.

📂 [User Guide & FAQs](https://github.com/your-repo/wiki/User-Guide-FAQs) – How to upload files, interpret AI feedback, and troubleshoot issues.

***

🚀 Copper is in active development! Stay tuned for more updates and feature enhancements.
