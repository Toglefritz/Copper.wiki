# Parsing KiCAD PCB Design Files

The Copper app provides automated analysis and visualization of PCB designs by parsing `.kicad_pcb` files—KiCAD's native PCB layout format. This document explains how the Copper app parses these files, highlighting the roles of the `KiCadPCBParser` and `KiCadPCBDesign` classes.

---

## 🧠 Overview of the Parsing Process

1. **Input**: A user uploads a `.kicad_pcb` file to the Copper app.
2. **Parsing**: The file is parsed from its S-Expression format into a structured Dart object model.
3. **Representation**: The parsed data is wrapped in a `KiCadPCBDesign` object, which organizes all components, nets, and layers for further analysis.
4. **Analysis/Storage**: The structured data can then be used for AI analysis, display, or cloud storage.

---

## 🗂 KiCadPCBParser

_This is the component responsible for reading and interpreting the S-Expression structure of KiCAD PCB files._

### Key Responsibilities:
- Parse the textual S-Expression format into a Dart-native structure (`Map<String, dynamic>`).
- Identify and extract relevant structural sections such as:
  - `version`
  - `generator`
  - `layers`
  - `footprint` (components)
  - `net` (electrical connections)
- Return a usable data structure for further transformation by `KiCadPCBDesign`.

### Notes:
- The parser is tolerant of minor structural variations, ensuring compatibility across different KiCAD versions.
- Errors are handled gracefully with descriptive error messages if critical sections are missing or malformed.

---

## 🧱 KiCadPCBDesign

_This class transforms parsed raw data into a structured, object-oriented representation of the PCB design._

### Constructed Using:

```dart
KiCadPCBDesign.fromKiCadSExpr({
  required Map<String, dynamic> data,
  required String fileName,
})
```

### Main Fields

| Field              | Description |
|--------------------|-------------|
| `fileName`         | The original file name uploaded by the user |
| `version`          | The KiCAD format version from the file |
| `generator`        | The tool (e.g. `pcbnew`) that created the file |
| `generatorVersion` | The version of the tool used |
| `layers`           | A list of physical and logical layers parsed from the file |
| `components`       | List of placed components (footprints) with location and reference data |
| `nets`             | Electrical nets connecting components |

### Supported Methods

- `fromKiCadSExpr`: Creates a full design object from raw parsed data.
- `fromJson` / `toJson`: Used for serialization and deserialization of designs to/from cloud or local storage.
- `createCloudDocument`: Persists the parsed design to Azure Cosmos DB via the app's backend.

---

## 🔄 Example Flow

```dart
// Step 1: Parse the file content into an S-expression map
final parsedData = KiCadPCBParser().parse(fileContent);

// Step 2: Convert parsed data into a structured PCB design object
final design = KiCadPCBDesign.fromKiCadSExpr(
  data: parsedData,
  fileName: "example.kicad_pcb",
);

// Step 3: Use the design in the app (UI, analysis, or save to the cloud, Azure Cosmos DB)
await design.createCloudDocument();
```

## 🧪 JSON Support

To facilitate cloud storage and interoperation with JavaScript APIs (e.g., in web builds), the `KiCadPCBDesign` class supports JSON via:

```dart
// Convert from JSON
final design = KiCadPCBDesign.fromJson(json);

// Convert to JSON
final Map<String, dynamic> json = design.toJson();
```

## ✅ Summary

| Component          | Role |
|--------------------|------|
| `KiCadPCBParser`   | Parses raw `.kicad_pcb` text into a structured Dart object |
| `KiCadPCBDesign`   | Represents a complete PCB design in an object-oriented format |

Together, these two classes provide a robust and extensible system for working with KiCAD PCB files inside the Copper app.