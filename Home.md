
# LogKit 📜 – Flutter Logger with Hive Storage & Web Support

**LogKit** is a lightweight, cross-platform logging library for Flutter apps that wraps the popular [`logger`](https://pub.dev/packages/logger) package and adds:

- ✅ Persistent log storage with [Hive](https://pub.dev/packages/hive)
- ✅ Export to `.log` files (native) or downloadable files (web)
- ✅ Daily log rotation with auto-cleanup
- ✅ WebAssembly (WASM) compatible – safe for Flutter Web
- ✅ Full console output with log levels

---

## 🚀 Features

| Feature               | Description                                          |
|-----------------------|------------------------------------------------------|
| Console Logging        | Powered by the `logger` package                     |
| Hive-based Storage     | Logs persist in Hive (file on native, IndexedDB on web) |
| Daily Log Rotation     | Clears yesterday's logs before logging a new day     |
| Export Logs (Native)   | `.log` file written to app’s document directory     |
| Export Logs (Web)      | Triggers `.log` file download in browser             |
| Flutter & WASM Ready   | Fully supports Flutter Web & mobile/desktop         |

---

## 📦 Installation

Add this to your `pubspec.yaml`:

```yaml
dependencies:
  logkit: ^1.0.0
  hive: ^2.2.3
  path_provider: ^2.1.5
````

Then run:

```sh
flutter pub get
```

---

## ⚙️ Getting Started

### Step 1: Import

```dart
import 'package:logkit/logkit.dart';
```

### Step 2: Initialize (Must do before logging)

```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  final logger = UISLogger();
  await logger.initialize(); // initializes Hive
  runApp(MyApp());
}
```

---

## 🧪 Basic Usage

### Log messages:

```dart
final logger = UISLogger();
logger.log("This is an info log."); // default Level.info
logger.log("Something went wrong!", level: Level.error);
logger.log("Debugging details...", level: Level.debug);
```

### View all logs:

```dart
List<String> logs = logger.getAllLogs();
logs.forEach(print);
```

---

## 📂 Export Logs

### On Native (Android/iOS/Desktop):

```dart
final path = await logger.exportLogsToFile();
print("Logs exported to: $path");
```

### On Web:

```dart
logger.exportLogsToWeb(); // triggers browser download
```

---

## 🌐 Platform Support

| Platform | Storage               | Export Method    |
| -------- | --------------------- | ---------------- |
| Android  | Hive file in app dir  | `.log` file      |
| iOS      | Hive file in app dir  | `.log` file      |
| Web      | IndexedDB             | Browser download |
| Windows  | Hive file in user dir | `.log` file      |
| macOS    | Hive file in user dir | `.log` file      |
| Linux    | Hive file in user dir | `.log` file      |

---

## 🧠 FAQ

### Why do I need to call `initialize()`?

Hive requires initialization with a storage path on native platforms. You must call `await UISLogger().initialize()` before logging.

---

### Can I use it in Flutter Web?

Yes ✅ LogKit supports web using IndexedDB via Hive and exports logs using `dart:html` (conditionally imported).

---

### Is LogKit safe for production?

Yes! Version `1.0.0` is production-ready and tested across platforms.

---

## 🙌 Contributing

We welcome contributions! Feel free to:

* Fork the repo and submit a PR
* Open issues for bugs or ideas
* Improve platform-specific features (like file management)

---

## 📄 License

This project is licensed under the MIT License.
See [`[LICENSE](https://github.com/rahul-unity/logkit/blob/main/LICENSE)`](https://github.com/rahul-unity/logkit/blob/main/LICENSE) for details.

---

## 💬 Need Help?

Open an issue on the [[GitHub repository](https://github.com/rahul-unity/logkit/issues)](https://github.com/rahul-unity/logkit/issues) or start a discussion.

---

🚀 **Happy Logging with LogKit!**

```

---

