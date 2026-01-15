# GUDID Chronicles: Flutter Porting Guide

This guide provides step-by-step instructions to rebuild the **GUDID Chronicles** React application using **Flutter**. This will allow you to run the app on the Web, iOS, Android, and macOS/Windows from a single codebase.

---

## 1. Prerequisites

Before starting, ensure you have the following environment set up:

1.  **Flutter SDK**: [Install Guide](https://docs.flutter.dev/get-started/install)
2.  **VS Code** or **Android Studio**: With the Flutter & Dart plugins installed.
3.  **Google Gemini API Key**: The same key you used for the React app.

---

## 2. Project Setup

Open your terminal and run the following commands to generate the project structure.

```bash
# 1. Create a new Flutter project
flutter create gudid_chronicles

# 2. Navigate into the folder
cd gudid_chronicles

# 3. Add necessary dependencies
flutter pub add google_generative_ai  # For Gemini API
flutter pub add fl_chart              # For Charts (Bar, Line, Pie)
flutter pub add csv                   # For CSV Parsing
flutter pub add file_picker           # For uploading files
flutter pub add provider              # For State Management
flutter pub add google_fonts          # For typography
flutter pub add graphview             # For the Network Graph (D3 replacement)
```

---

## 3. Architecture Mapping (React vs. Flutter)

To help you understand the translation, here is how the concepts map:

| React Concept | Flutter Equivalent |
| :--- | :--- |
| **Component** (`.tsx`) | **Widget** (`StatelessWidget` / `StatefulWidget`) |
| **State** (`useState`) | `setState`, `Provider`, or `ChangeNotifier` |
| **Effect** (`useEffect`) | `initState()` method |
| **HTML/CSS** (`<div>`, classes) | **Widgets** (`Container`, `Column`, `Row`, `Card`) |
| **D3.js** | `graphview` package |
| **Recharts** | `fl_chart` package |

---

## 4. Implementation Steps

We will create a clean structure in the `lib/` folder.

### Step 1: Define Data Models (`lib/models.dart`)

Convert the TypeScript interfaces (`types.ts`) into Dart classes.

```dart
class PackingListItem {
  final String supplierName;
  final String deliverDate;
  final String customer;
  final String licenseID;
  final String deviceCategory;
  final String udi;
  final String deviceName;
  final String lotNumber;
  final String modelNum;
  final String numbers; // Kept as string to match logic, parsed later
  final String unit;

  PackingListItem({
    required this.supplierName,
    required this.deliverDate,
    required this.customer,
    required this.licenseID,
    required this.deviceCategory,
    required this.udi,
    required this.deviceName,
    required this.lotNumber,
    required this.modelNum,
    required this.numbers,
    required this.unit,
  });

  factory PackingListItem.fromCsv(List<dynamic> row, Map<String, int> headerMap) {
    // Helper to safely get value or empty string
    String get(String key) => row.length > headerMap[key]! ? row[headerMap[key]!].toString().trim() : '';

    return PackingListItem(
      supplierName: get('Suppliername'),
      deliverDate: get('deliverdate'),
      customer: get('customer'),
      licenseID: get('licenseID'),
      deviceCategory: get('DeviceCategory'),
      udi: get('UDI'),
      deviceName: get('DeviceName'),
      lotNumber: get('LotNumber'),
      modelNum: get('ModelNum'),
      numbers: get('Numbers'),
      unit: get('Unit'),
    );
  }
}

class Agent {
  final String name;
  final String role;
  final String description;
  final String promptTemplate;

  Agent(this.name, this.role, this.description, this.promptTemplate);
}
```

### Step 2: Global State Management (`lib/app_state.dart`)

Instead of `App.tsx` handling all state, we use a `ChangeNotifier`.

```dart
import 'package:flutter/material.dart';
import 'package:csv/csv.dart';
import 'models.dart';

class AppState extends ChangeNotifier {
  List<PackingListItem> _data = [];
  List<PackingListItem> get data => _data;

  // Filter state
  String? _filterField;
  String? _filterValue;

  void loadCsvData(String csvText) {
    try {
      List<List<dynamic>> rows = const CsvToListConverter().convert(csvText, eol: '\n');
      if (rows.isEmpty) return;

      // Map headers
      final headers = rows[0].map((e) => e.toString().trim()).toList();
      Map<String, int> headerMap = { for (var e in headers) e : headers.indexOf(e) };

      _data = [];
      // Skip header row
      for (int i = 1; i < rows.length; i++) {
        _data.add(PackingListItem.fromCsv(rows[i], headerMap));
      }
      notifyListeners();
    } catch (e) {
      print("Error parsing CSV: $e");
    }
  }

  List<PackingListItem> get filteredData {
    if (_filterField == null || _filterValue == null) return _data;
    
    return _data.where((item) {
      switch (_filterField) {
        case 'Customer': return item.customer == _filterValue;
        case 'Device': return item.deviceName == _filterValue;
        default: return true;
      }
    }).toList();
  }
}
```

### Step 3: AI Integration (`lib/gemini_service.dart`)

Use the `google_generative_ai` package.

```dart
import 'package:google_generative_ai/google_generative_ai.dart';

class GeminiService {
  // IMPORTANT: For production, use a backend proxy. For dev, define key here.
  static const String apiKey = 'YOUR_API_KEY_HERE'; 

  Future<String> generateResponse(String prompt, String modelName, String systemInstruction) async {
    final model = GenerativeModel(
      model: modelName, 
      apiKey: apiKey,
      systemInstruction: Content.system(systemInstruction),
    );

    final content = [Content.text(prompt)];
    try {
      final response = await model.generateContent(content);
      return response.text ?? "No response.";
    } catch (e) {
      return "Error: $e";
    }
  }
}
```

### Step 4: The UI - Dashboard (`lib/dashboard_screen.dart`)

This screen will hold your Charts and Tables.

```dart
import 'package:flutter/material.dart';
import 'package:fl_chart/fl_chart.dart';
import 'package:provider/provider.dart';
import 'app_state.dart';

class DashboardScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final state = context.watch<AppState>();
    
    return SingleChildScrollView(
      padding: EdgeInsets.all(16),
      child: Column(
        children: [
          // KPI Cards
          Row(
            children: [
              _buildKpiCard("Total Records", "${state.filteredData.length}", Colors.blue),
              _buildKpiCard("Active Customers", "${state.filteredData.map((e)=>e.customer).toSet().length}", Colors.green),
            ],
          ),
          SizedBox(height: 20),
          // Chart Placeholder (Implementing full charts takes verbose code in Flutter)
          Container(
            height: 300,
            padding: EdgeInsets.all(16),
            decoration: BoxDecoration(color: Colors.white, borderRadius: BorderRadius.circular(12)),
            child: BarChart(
              BarChartData(
                // Logic to map state.filteredData to BarChartGroupData goes here
                barGroups: [], 
              ),
            ),
          ),
          // Add Tables, PieCharts, etc. following similar patterns
        ],
      ),
    );
  }

  Widget _buildKpiCard(String title, String value, Color color) {
    return Expanded(
      child: Card(
        child: Padding(
          padding: EdgeInsets.all(16),
          child: Column(
            children: [
              Text(title, style: TextStyle(color: Colors.grey)),
              Text(value, style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold, color: color)),
            ],
          ),
        ),
      ),
    );
  }
}
```

### Step 5: The UI - Agent HQ (`lib/agent_screen.dart`)

The interface to select agents and call Gemini.

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'app_state.dart';
import 'gemini_service.dart';

class AgentScreen extends StatefulWidget {
  @override
  _AgentScreenState createState() => _AgentScreenState();
}

class _AgentScreenState extends State<AgentScreen> {
  String result = "";
  bool isLoading = false;
  
  void runAgent() async {
    final state = context.read<AppState>();
    setState(() => isLoading = true);
    
    // Create data context (first 50 items)
    String dataContext = state.filteredData.take(50).map((e) => "${e.deviceName}, ${e.customer}").join("\n");
    
    String response = await GeminiService().generateResponse(
      "Analyze this data: $dataContext", 
      "gemini-1.5-flash",
      "You are a Supply Chain Expert."
    );
    
    setState(() {
      result = response;
      isLoading = false;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: EdgeInsets.all(16),
      child: Column(
        children: [
          ElevatedButton(
            onPressed: isLoading ? null : runAgent,
            child: isLoading ? CircularProgressIndicator() : Text("Run AI Analysis"),
          ),
          SizedBox(height: 20),
          Expanded(
            child: SingleChildScrollView(
              child: SelectableText(result),
            ),
          ),
        ],
      ),
    );
  }
}
```

### Step 6: Main Entry Point (`lib/main.dart`)

Wire everything together with a `BottomNavigationBar`.

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'package:file_picker/file_picker.dart';
import 'app_state.dart';
import 'dashboard_screen.dart';
import 'agent_screen.dart';

void main() {
  runApp(
    ChangeNotifierProvider(
      create: (_) => AppState(),
      child: MyApp(),
    ),
  );
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'GUDID Chronicles',
      theme: ThemeData(
        useMaterial3: true,
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.blue),
      ),
      home: HomeScreen(),
    );
  }
}

class HomeScreen extends StatefulWidget {
  @override
  _HomeScreenState createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  int _index = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text("GUDID Chronicles"),
        actions: [
          IconButton(
            icon: Icon(Icons.upload_file),
            onPressed: () async {
              FilePickerResult? result = await FilePicker.platform.pickFiles();
              if (result != null) {
                // For Web, use bytes. For Mobile, use path.
                String content = String.fromCharCodes(result.files.first.bytes!);
                context.read<AppState>().loadCsvData(content);
              }
            },
          )
        ],
      ),
      body: _index == 0 ? DashboardScreen() : AgentScreen(),
      bottomNavigationBar: BottomNavigationBar(
        currentIndex: _index,
        onTap: (i) => setState(() => _index = i),
        items: [
          BottomNavigationBarItem(icon: Icon(Icons.dashboard), label: "Dashboard"),
          BottomNavigationBarItem(icon: Icon(Icons.smart_toy), label: "Agent HQ"),
        ],
      ),
    );
  }
}
```

---

## 5. Running the App

1.  **Select Device**: Choose Chrome (Web) or a Simulator in VS Code.
2.  **Run**: Press `F5` or type `flutter run` in the terminal.

### Key Considerations for Production
*   **API Key Security**: In the React app, we used `process.env`. In Flutter, use `--dart-define` during build time to inject keys securely, or use a package like `flutter_dotenv`.
*   **Performance**: `graphview` (Force Directed Graph) can be slow with thousands of nodes on mobile. Consider simplifying the graph or using a WebGL-based renderer (like `flutter_gl`) if performance drops.
*   **Web Deployment**: Build with `flutter build web`. You can host the output in the `/build/web` folder on Netlify just like your React app!

