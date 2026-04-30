# Dart & Flutter Coding Guide

This page explains the Dart language concepts and Flutter patterns used throughout the Bones and All frontend. It is intended as a reference for understanding the existing codebase and writing consistent new code.

---

## Dart Basics

### Strong Typing
Dart is a strongly typed language — every variable has a type and the compiler catches type mismatches before the app runs.

```dart
String name = 'Kaitlyn';   // always a String
int age = 22;              // always an int
double painScale = 7.5;    // always a double
bool isLoggedIn = false;   // always a bool
```

### Null Safety
Dart uses null safety — a variable cannot be null unless you explicitly allow it with `?`.

```dart
String name = 'Kaitlyn';   // can never be null
String? displayName;       // can be null — user might not have set one

// Safe access with null-aware operator
Text(displayName ?? 'No name set'); // shows fallback if null
Text(displayName ?? '');            // shows empty string if null
```

This is used throughout the app — for example `widget.log['journal_entry']` might be null if the user didn't write a journal entry, so it's always checked before use.

### `final` and `const`
```dart
final name = 'Bones and All'; // set once, cannot be reassigned
const color = Color(0xFF4A6741); // compile-time constant — even more efficient
```

Use `final` for values you set once at runtime. Use `const` for values known at compile time like colors, padding values, and static text.

---

## Async / Await

Almost every interaction with the backend is asynchronous — the app sends a request and waits for a response without freezing the UI.

```dart
// This function returns a Future — it will complete at some point in the future
Future<void> _loadBlocks() async {
  final data = await BlocksApi.getBlocks(); // wait for the API call to finish
  setState(() {
    _blocks = data.map((b) => Block.fromJson(b)).toList();
  });
}
```

**Key rules:**
- Any function that uses `await` must be marked `async`
- `Future<void>` means the function runs asynchronously but returns nothing
- `Future<List<dynamic>>` means it returns a list when complete
- Always `await` API calls — never fire and forget unless intentional

### Error handling in async functions
```dart
Future<void> _loadBlocks() async {
  try {
    final data = await BlocksApi.getBlocks();
    setState(() => _blocks = data.map((b) => Block.fromJson(b)).toList());
  } catch (e) {
    // Show error to user
    ScaffoldMessenger.of(context).showSnackBar(
      const SnackBar(content: Text('Could not load blocks')),
    );
  }
}
```

---

## StatefulWidget vs StatelessWidget

### StatelessWidget
Used when the widget never changes after it's built. No internal state.

```dart
class LandingScreen extends StatelessWidget {
  const LandingScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(child: Text('Bones and All')),
    );
  }
}
```

Used in the app for: `LandingScreen`, `ManualScreen`, `SummaryScreen`

### StatefulWidget
Used when the widget needs to update — loading data, toggling switches, form inputs.

```dart
class MainScreen extends StatefulWidget {
  const MainScreen({super.key});

  @override
  State<MainScreen> createState() => _MainScreenState();
}

class _MainScreenState extends State<MainScreen> {
  List<Block> _blocks = [];     // state variable
  bool _loading = true;         // state variable

  @override
  void initState() {
    super.initState();
    _loadBlocks(); // runs once when screen first appears
  }

  Future<void> _loadBlocks() async {
    final data = await BlocksApi.getBlocks();
    setState(() {              // setState triggers a rebuild
      _blocks = data.map((b) => Block.fromJson(b)).toList();
      _loading = false;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: _loading
          ? const CircularProgressIndicator()
          : ListView(...),
    );
  }
}
```

**Rule of thumb:** If the screen fetches data or has toggles/inputs, use `StatefulWidget`. If it just displays fixed content, use `StatelessWidget`.

---

## setState

`setState` is how you tell Flutter that something changed and the UI needs to rebuild.

```dart
// Wrong — UI won't update
_loading = false;

// Correct — triggers rebuild
setState(() {
  _loading = false;
});
```

Only put the minimum inside `setState` — heavy work like API calls goes outside.

```dart
// Wrong — API call inside setState
setState(() {
  _blocks = await BlocksApi.getBlocks(); // can't await inside setState
});

// Correct — API call outside, only state update inside
final data = await BlocksApi.getBlocks();
setState(() {
  _blocks = data;
});
```

---

## initState

`initState` runs once when a `StatefulWidget` is first inserted into the widget tree. Used to load initial data.

```dart
@override
void initState() {
  super.initState();  // always call super first
  _loadBlocks();      // start loading data
}
```

You cannot `await` directly in `initState` — call an async function instead.

---

## mounted Check

After an async operation completes, the widget might have been removed from the screen (user navigated away). Always check `mounted` before calling `setState` after an `await`:

```dart
Future<void> _submit() async {
  final log = await LogsApi.createOrUpdateLog(...);

  if (mounted) {  // is the widget still on screen?
    setState(() => _submitting = false);
    Navigator.pushReplacement(...);
  }
}
```

This prevents the common `setState called after dispose` error.

---

## Widget Tree

Flutter UIs are built by nesting widgets. Every screen is a tree of widgets where each widget is responsible for one thing.

```dart
Scaffold(                          // provides basic screen structure
  appBar: AppBar(                  // top bar
    title: Text('Bones and All'),
  ),
  body: ListView(                  // scrollable list
    children: [
      Card(                        // individual card
        child: ListTile(           // row with leading icon and text
          leading: Icon(Icons.favorite),
          title: Text('Pain'),
        ),
      ),
    ],
  ),
)
```

**Common layout widgets used in this app:**

| Widget | Purpose |
|--------|---------|
| `Scaffold` | Basic screen structure with appBar, body, drawer |
| `Column` | Stack children vertically |
| `Row` | Stack children horizontally |
| `ListView` | Scrollable vertical list |
| `SingleChildScrollView` | Makes content scrollable when keyboard appears |
| `Padding` | Adds space around a widget |
| `SizedBox` | Fixed size space between widgets |
| `Expanded` | Makes a child fill available space |
| `Center` | Centers a child |
| `Card` | Elevated container with rounded corners |
| `Stack` | Overlaps children on top of each other |

---

## Navigation

Flutter uses a navigation stack — screens are pushed on and popped off.

```dart
// Go to a new screen (can go back)
Navigator.push(
  context,
  MaterialPageRoute(builder: (_) => const RecordsScreen(block: block)),
);

// Go to a new screen and remove current screen from stack
Navigator.pushReplacement(
  context,
  MaterialPageRoute(builder: (_) => const MainScreen()),
);

// Go to a new screen and remove ALL previous screens
Navigator.of(context).pushAndRemoveUntil(
  MaterialPageRoute(builder: (_) => const LandingScreen()),
  (_) => false,
);

// Go back to previous screen
Navigator.pop(context);

// Go back and pass a value (used in log deletion to trigger refresh)
Navigator.pop(context, true);
```

**When to use each:**
- `push` — normal forward navigation (block detail → questionnaire)
- `pushReplacement` — when you don't want the user to go back (questionnaire → summary)
- `pushAndRemoveUntil` — after login/logout so back button doesn't return to wrong screen
- `pop` — back button behavior, cancel dialogs

---

## BuildContext

`BuildContext` is how widgets find their position in the widget tree. It's required for navigation, showing dialogs, and accessing providers.

```dart
@override
Widget build(BuildContext context) {  // context is always available here
  return ElevatedButton(
    onPressed: () {
      Navigator.push(context, ...);  // use context for navigation
    },
  );
}
```

**Common mistake — using context across async gaps:**
```dart
// Wrong — context might be invalid after await
Future<void> _save() async {
  await ProfileApi.updateProfile(...);
  Navigator.pop(context); // context may be stale here
}

// Correct — check mounted first
Future<void> _save() async {
  await ProfileApi.updateProfile(...);
  if (mounted) Navigator.pop(context);
}
```

---

## Provider and Consumer

The app uses `provider` for global auth state. Any widget can read auth state without passing it manually through every widget.

```dart
// Read auth state (won't rebuild on change)
final auth = context.read<AuthProvider>();
await auth.logout();

// Watch auth state (rebuilds when it changes)
final auth = context.watch<AuthProvider>();
return auth.isLoggedIn ? MainScreen() : LandingScreen();
```

Use `read` when you just need to call a method. Use `watch` when the UI should react to state changes.

---

## JSON and Models

API responses come back as raw JSON strings. `jsonDecode` converts them to Dart Maps:

```dart
final res = await ApiClient.get('/api/blocks');
final data = jsonDecode(res.body); // List<dynamic> or Map<String, dynamic>
```

Models convert raw maps into typed Dart objects:

```dart
class Block {
  final String id;
  final String name;
  final String blockType;

  Block({required this.id, required this.name, required this.blockType});

  // Factory constructor — creates a Block from a JSON map
  factory Block.fromJson(Map<String, dynamic> j) => Block(
    id: j['id'],
    name: j['name'],
    blockType: j['block_type'],
  );
}

// Usage
final blocks = data.map((b) => Block.fromJson(b)).toList();
```

This means screens work with `Block` objects rather than raw maps — safer and easier to read.

---

## Conditional Rendering

Flutter uses Dart expressions directly in the widget tree for conditional UI:

```dart
// Ternary — show one thing or another
body: _loading
    ? const CircularProgressIndicator()
    : ListView(...),

// If statement with spread — add widgets conditionally
Column(
  children: [
    const Text('Always shown'),
    if (_error != null)
      Text(_error!, style: TextStyle(color: Colors.red)),
    if (_enabled) ...[
      const SizedBox(height: 16),
      const Text('Only shown when enabled'),
    ],
  ],
),
```

---

## Common Patterns in This Codebase

### Loading state pattern
Every screen that fetches data uses this pattern:
```dart
bool _loading = true;

// initState calls _load()
// _load() sets _loading = false in setState when done
// build shows CircularProgressIndicator while loading
body: _loading
    ? const Center(child: CircularProgressIndicator())
    : actualContent,
```

### Submit button pattern
Every form submission uses this to prevent double taps:
```dart
bool _submitting = false;

ElevatedButton(
  onPressed: _submitting ? null : _submit, // null disables the button
  child: _submitting
      ? const CircularProgressIndicator(color: Colors.white)
      : const Text('Submit'),
),
```

### Empty state pattern
Lists always handle the empty case:
```dart
_blocks.isEmpty
    ? const Center(child: Text('No blocks added yet.'))
    : ListView.builder(...),
```

### Dialog confirmation pattern
Destructive actions always confirm first:
```dart
final confirm = await showDialog<bool>(
  context: context,
  builder: (_) => AlertDialog(
    title: const Text('Delete Block'),
    content: const Text('This cannot be undone.'),
    actions: [
      TextButton(onPressed: () => Navigator.pop(context, false), child: const Text('Cancel')),
      TextButton(onPressed: () => Navigator.pop(context, true), child: const Text('Delete')),
    ],
  ),
);
if (confirm != true) return; // user cancelled
// proceed with deletion
```
