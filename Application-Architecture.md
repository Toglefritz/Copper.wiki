# Application Architecture

Copper is designed as a web application that processes PCB design files from various EDA tools and provides AI-powered insights. The application architecture consists of multiple components that work together to parse, analyze, and generate recommendations for PCB designs.

## 🔍 Overview
Copper follows a modular architecture that allows it to:

✅ Parse PCB design files from multiple EDA tools (starting with KiCAD).

✅ Create an internal representation of PCB designs for consistent analysis.

✅ Generate structured prompts based on user queries.

✅ Leverage Azure OpenAI Services via Azure Functions for AI-powered recommendations.

This modular approach enables scalability and makes it easier to support additional PCB file formats in the future.

## 🛠 Architecture Components
Copper consists of the following key components:

**1️⃣ File Parsing Module**
Extracts components, nets, traces, layers, and design rules from PCB files.
Supports KiCCAD (.kicad_pcb) format and will expand to Altium, Eagle, etc.
Converts raw PCB data into an internal representation for standardized analysis.

📂 Related Page: [Parsing PCB Design Files](https://github.com/your-repo/wiki/Parsing-PCB-Design-Files)

**2️⃣ Internal Representation Engine**
Converts extracted PCB data into a structured format independent of the original file type.
Ensures consistent AI analysis regardless of the EDA tool used.
Stores key PCB design attributes, such as:

🔹 Component footprints & placements

🔹 Copper traces & vias

🔹 Layer structure & net connections

🔹 Design constraints (DRC/ERC rules)

📂 Related Page: [Using Internal Representation for AI Analysis](https://github.com/your-repo/wiki/Internal-Representation-AI-Analysis)

**3️⃣ AI Query Generation Module**
Converts parsed PCB data + user queries into structured AI prompts.
Formats questions based on design rules, optimization goals, or manufacturing concerns.
Sends structured queries to Azure OpenAI Services for analysis.

📂 Related Page: [AI-Powered PCB Analysis](https://github.com/your-repo/wiki/AI-Powered-PCB-Analysis)

**4️⃣ Azure OpenAI & API Layer**
Uses Azure Functions as a secure intermediary for AI requests.
Prevents direct API key exposure by handling authentication in serverless functions.
Processes AI-generated responses and formats insights for easy user interpretation.

📂 Related Page: [Azure OpenAI & API Integration](https://github.com/your-repo/wiki/Azure-OpenAI-Integration)