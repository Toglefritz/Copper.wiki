# Parsing PCB Design Files

## Overview
The Copper application processes PCB design files by parsing and extracting key design information from supported EDA tools. This process involves:

* Reading the PCB file format (starting with KiCad's .kicad_pcb).
* Extracting key data such as layers, components, and nets.
* Converting this data into an internal representation for AI analysis.
* Currently, Copper supports KiCad PCB files, which use the S-Expression format to define PCB structures. Future expansions will include other file formats such as Altium and Eagle.

## 🔍 Parsing Workflow
**1️⃣ Reading the PCB File**
* The application loads the .kicad_pcb file and converts it into a structured S-Expression (S-Expr) tree.
* This allows for hierarchical data extraction.

**2️⃣ Extracting PCB Information**
The KiCadPCBDesign class is responsible for parsing the extracted data and structuring it into an object-oriented model. Key elements include:

* Version & Metadata – Identifies the KiCad version and the tool that generated the file.
* Layers – Extracts physical and logical PCB layers.
* Components (Footprints) – Retrieves placed components and their positions.

**3️⃣ Creating an Internal Representation**
* Parsed data is structured into an internal format independent of the original file type.
* This ensures compatibility with AI-based analysis and future EDA tool support.

## 🔬 Parsing KiCad PCB Files (S-Expressions)
Copper uses a factory constructor in `KiCadPCBDesign` to convert raw S-Expression data into an organized object model.

### Extracting Metadata
The following elements are parsed from the .kicad_pcb file:

* **File Version** – Retrieved from the version field.
* **Generator Information** – Extracted from the generator and generator_version fields.

### Parsing Layers
The layers section defines all PCB layers, including:

✅ Copper layers (F.Cu, B.Cu)

✅ Silkscreen layers (F.SilkS, B.SilkS)

✅ Mask layers (F.Mask, B.Mask)

Conversion to Internal Format:
* Extracts each layer using the KiCadPCBLayer class.
* Converts raw S-Expr data into structured layer objects.

### Extracting Components (Footprints)
All placed components are stored under footprint elements in the .kicad_pcb file.

The parser:
* Scans for footprint definitions.
* Extracts component reference, position, rotation, and layer information.
* Converts raw data into `KiCadPCBComponent` objects.

### Parsing Electrical Nets
The net elements define electrical connections between components.

The parser:
* Identifies unique net names.
* Maps nets to connected components.
* Stores them as KiCadPCBNet objects for later analysis.

## 🛠 Code Implementation Summary
The `KiCadPCBDesign.fromKiCadSExpr()` function:

✅ Reads the S-Expression structure from the .kicad_pcb file.

✅ Identifies key sections (metadata, layers, components, nets).

✅ Extracts relevant details and converts them into structured objects.

✅ Stores them in an internal representation for AI-powered analysis.
