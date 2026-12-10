# Lab Session 11 — Animation Exercises

**Goal:** Create interactive Flutter apps with animations and gesture handling.

Each code block below is a complete, single-file example. Paste it into
`main.dart` in [DartPad](https://dartpad.dev/) or another online Flutter IDE.

> DartPad currently requires `package:flutter/material.dart`. For local projects
> that use `material_ui`, replace that import with
> `package:material_ui/material_ui.dart`.

## Exercise 1 — Basic Animation (10 min)

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MaterialApp(home: AnimatedContainerPage()));
}

class AnimatedContainerPage extends StatefulWidget {
  const AnimatedContainerPage({super.key});

  @override
  State<AnimatedContainerPage> createState() =>
      _AnimatedContainerPageState();
}

class _AnimatedContainerPageState extends State<AnimatedContainerPage> {
  bool _expanded = false;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Animated Container'),
      ),
      body: Center(
        child: GestureDetector(
          onTap: () {
            setState(() {
              _expanded = !_expanded;
            });
          },
          child: AnimatedContainer(
            width: _expanded ? 200 : 100,
            height: _expanded ? 200 : 100,
            duration: const Duration(milliseconds: 500),
            curve: Curves.easeInOut,
            decoration: BoxDecoration(
              color: _expanded ? Colors.red : Colors.blue,
              borderRadius: BorderRadius.circular(12),
            ),
            child: const Center(
              child: Text(
                'Click me!',
                style: TextStyle(color: Colors.white),
              ),
            ),
          ),
        ),
      ),
    );
  }
}
```

## Exercise 2 — AnimatedList with Swipe (10 min)

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MaterialApp(home: AnimatedListPage()));
}

class AnimatedListPage extends StatefulWidget {
  const AnimatedListPage({super.key});

  @override
  State<AnimatedListPage> createState() => _AnimatedListPageState();
}

class _AnimatedListPageState extends State<AnimatedListPage> {
  final GlobalKey<AnimatedListState> _listKey =
      GlobalKey<AnimatedListState>();
  final List<String> _items = ['Item 1', 'Item 2', 'Item 3'];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Animated List'),
      ),
      body: AnimatedList(
        key: _listKey,
        initialItemCount: _items.length,
        itemBuilder: (context, index, animation) {
          return _buildAnimatedItem(_items[index], animation);
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _addItem,
        tooltip: 'Add item',
        child: const Icon(Icons.add),
      ),
    );
  }

  Widget _buildAnimatedItem(
    String item,
    Animation<double> animation,
  ) {
    return SizeTransition(
      sizeFactor: animation,
      child: Dismissible(
        key: ValueKey(item),
        direction: DismissDirection.endToStart,
        onDismissed: (_) => _deleteItemByValue(item),
        background: Container(
          alignment: Alignment.centerRight,
          color: Colors.red,
          padding: const EdgeInsets.symmetric(horizontal: 24),
          child: const Icon(Icons.delete, color: Colors.white),
        ),
        child: ListTile(
          title: Text(item),
          trailing: IconButton(
            icon: const Icon(Icons.delete),
            onPressed: () => _deleteItemByValue(item),
          ),
        ),
      ),
    );
  }

  void _addItem() {
    final index = _items.length;
    _items.add('Item ${index + 1}');
    _listKey.currentState?.insertItem(
      index,
      duration: const Duration(milliseconds: 300),
    );
  }

  void _deleteItemByValue(String item) {
    final index = _items.indexOf(item);
    if (index == -1) {
      return;
    }

    _listKey.currentState?.removeItem(
      index,
      (context, animation) {
        return _buildAnimatedItem(item, animation);
      },
      duration: const Duration(milliseconds: 300),
    );
    setState(() {
      _items.removeAt(index);
    });
  }
}
```

## Exercise 3 — Gesture Detection (10 min)

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MaterialApp(home: GestureDetectionPage()));
}

class GestureDetectionPage extends StatefulWidget {
  const GestureDetectionPage({super.key});

  @override
  State<GestureDetectionPage> createState() =>
      _GestureDetectionPageState();
}

class _GestureDetectionPageState extends State<GestureDetectionPage> {
  String _lastAction = 'No action yet';
  Offset _position = Offset.zero;
  bool _isDragging = false;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Gesture Detection'),
      ),
      body: Center(
        child: GestureDetector(
          onTap: () => setState(() => _lastAction = 'Tapped'),
          onDoubleTap: () => setState(() => _lastAction = 'Double tapped'),
          onLongPress: () => setState(() => _lastAction = 'Long pressed'),
          onPanUpdate: (details) {
            setState(() {
              _position = details.localPosition;
              _isDragging = true;
              _lastAction = 'Dragging';
            });
          },
          onPanEnd: (_) {
            setState(() => _isDragging = false);
          },
          child: AnimatedContainer(
            width: 220,
            height: 220,
            duration: const Duration(milliseconds: 200),
            decoration: BoxDecoration(
              color: _isDragging ? Colors.green : Colors.blue,
              shape: BoxShape.circle,
            ),
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                Text(
                  _lastAction,
                  style: const TextStyle(
                    color: Colors.white,
                    fontSize: 20,
                    fontWeight: FontWeight.bold,
                  ),
                ),
                const SizedBox(height: 12),
                Text(
                  'Position: '
                  '${_position.dx.toStringAsFixed(0)}, '
                  '${_position.dy.toStringAsFixed(0)}',
                  style: const TextStyle(color: Colors.white),
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }
}
```

## Exercise 4 — Hero Animation (10 min)

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MaterialApp(home: HeroHomePage()));
}

class HeroHomePage extends StatelessWidget {
  const HeroHomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Hero Animation'),
      ),
      body: GridView.builder(
        padding: const EdgeInsets.all(12),
        gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
          crossAxisCount: 2,
          mainAxisSpacing: 12,
          crossAxisSpacing: 12,
        ),
        itemCount: 10,
        itemBuilder: (context, index) {
          return Hero(
            tag: 'item_$index',
            child: Material(
              color: Colors.blue,
              child: InkWell(
                onTap: () {
                  Navigator.push(
                    context,
                    MaterialPageRoute<void>(
                      builder: (context) =>
                          HeroDetailPage(itemIndex: index),
                    ),
                  );
                },
                child: Center(
                  child: Text(
                    'Item $index',
                    style: const TextStyle(
                      color: Colors.white,
                      fontSize: 20,
                    ),
                  ),
                ),
              ),
            ),
          );
        },
      ),
    );
  }
}

class HeroDetailPage extends StatelessWidget {
  const HeroDetailPage({
    super.key,
    required this.itemIndex,
  });

  final int itemIndex;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Item $itemIndex'),
      ),
      body: Center(
        child: Hero(
          tag: 'item_$itemIndex',
          child: Material(
            color: Colors.blue,
            child: SizedBox(
              width: 200,
              height: 200,
              child: Center(
                child: Text(
                  'Item $itemIndex',
                  style: const TextStyle(
                    color: Colors.white,
                    fontSize: 24,
                  ),
                ),
              ),
            ),
          ),
        ),
      ),
    );
  }
}
```

## Exercise 5 — Complete Interactive App (20 min)

Paste this complete example into a single online `main.dart` file:

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const AnimationsLabApp());
}

class AnimationsLabApp extends StatelessWidget {
  const AnimationsLabApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Animations Lab',
      theme: ThemeData(
        colorSchemeSeed: Colors.blue,
        useMaterial3: true,
      ),
      home: const HomeScreen(),
    );
  }
}

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    const destinations = [
      ('Animated Container', AnimatedContainerPage()),
      ('Animated List', AnimatedListPage()),
      ('Gesture Detection', GestureDetectionPage()),
      ('Hero Animation', HeroHomePage()),
    ];

    return Scaffold(
      appBar: AppBar(
        title: const Text('Interactive Animations'),
      ),
      body: GridView.builder(
        padding: const EdgeInsets.all(16),
        gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
          crossAxisCount: 2,
          mainAxisSpacing: 12,
          crossAxisSpacing: 12,
        ),
        itemCount: destinations.length,
        itemBuilder: (context, index) {
          final (title, destination) = destinations[index];

          return Card(
            clipBehavior: Clip.antiAlias,
            child: InkWell(
              onTap: () {
                Navigator.push(
                  context,
                  MaterialPageRoute<void>(
                    builder: (context) => destination,
                  ),
                );
              },
              child: Center(
                child: Padding(
                  padding: const EdgeInsets.all(16),
                  child: Text(
                    title,
                    textAlign: TextAlign.center,
                  ),
                ),
              ),
            ),
          );
        },
      ),
    );
  }
}

class AnimatedContainerPage extends StatefulWidget {
  const AnimatedContainerPage({super.key});

  @override
  State<AnimatedContainerPage> createState() =>
      _AnimatedContainerPageState();
}

class _AnimatedContainerPageState extends State<AnimatedContainerPage> {
  bool _expanded = false;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Animated Container')),
      body: Center(
        child: GestureDetector(
          onTap: () => setState(() => _expanded = !_expanded),
          child: AnimatedContainer(
            width: _expanded ? 200 : 100,
            height: _expanded ? 200 : 100,
            duration: const Duration(milliseconds: 500),
            curve: Curves.easeInOut,
            decoration: BoxDecoration(
              color: _expanded ? Colors.red : Colors.blue,
              borderRadius: BorderRadius.circular(12),
            ),
            child: const Center(
              child: Text(
                'Click me!',
                style: TextStyle(color: Colors.white),
              ),
            ),
          ),
        ),
      ),
    );
  }
}

class AnimatedListPage extends StatefulWidget {
  const AnimatedListPage({super.key});

  @override
  State<AnimatedListPage> createState() => _AnimatedListPageState();
}

class _AnimatedListPageState extends State<AnimatedListPage> {
  final GlobalKey<AnimatedListState> _listKey =
      GlobalKey<AnimatedListState>();
  final List<String> _items = ['Item 1', 'Item 2', 'Item 3'];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Animated List')),
      body: AnimatedList(
        key: _listKey,
        initialItemCount: _items.length,
        itemBuilder: (context, index, animation) {
          return SizeTransition(
            sizeFactor: animation,
            child: ListTile(title: Text(_items[index])),
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _addItem,
        child: const Icon(Icons.add),
      ),
    );
  }

  void _addItem() {
    final index = _items.length;
    setState(() {
      _items.add('Item ${index + 1}');
    });
    _listKey.currentState?.insertItem(index);
  }
}

class GestureDetectionPage extends StatefulWidget {
  const GestureDetectionPage({super.key});

  @override
  State<GestureDetectionPage> createState() =>
      _GestureDetectionPageState();
}

class _GestureDetectionPageState extends State<GestureDetectionPage> {
  String _lastAction = 'Tap, double tap, long press, or drag';
  Offset _position = Offset.zero;
  bool _isDragging = false;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Gesture Detection')),
      body: Center(
        child: GestureDetector(
          onTap: () => setState(() => _lastAction = 'Tapped'),
          onDoubleTap: () => setState(() => _lastAction = 'Double tapped'),
          onLongPress: () => setState(() => _lastAction = 'Long pressed'),
          onPanUpdate: (details) {
            setState(() {
              _position = details.localPosition;
              _isDragging = true;
              _lastAction = 'Dragging';
            });
          },
          onPanEnd: (_) => setState(() => _isDragging = false),
          child: AnimatedContainer(
            width: 220,
            height: 220,
            duration: const Duration(milliseconds: 200),
            decoration: BoxDecoration(
              color: _isDragging ? Colors.green : Colors.blue,
              shape: BoxShape.circle,
            ),
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                Padding(
                  padding: const EdgeInsets.all(16),
                  child: Text(
                    _lastAction,
                    textAlign: TextAlign.center,
                    style: const TextStyle(color: Colors.white),
                  ),
                ),
                Text(
                  '${_position.dx.toStringAsFixed(0)}, '
                  '${_position.dy.toStringAsFixed(0)}',
                  style: const TextStyle(color: Colors.white),
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }
}

class HeroHomePage extends StatelessWidget {
  const HeroHomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Hero Animation')),
      body: GridView.builder(
        padding: const EdgeInsets.all(12),
        gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
          crossAxisCount: 2,
          mainAxisSpacing: 12,
          crossAxisSpacing: 12,
        ),
        itemCount: 10,
        itemBuilder: (context, index) {
          return Hero(
            tag: 'item_$index',
            child: Material(
              color: Colors.blue,
              child: InkWell(
                onTap: () {
                  Navigator.push(
                    context,
                    MaterialPageRoute<void>(
                      builder: (context) =>
                          HeroDetailPage(itemIndex: index),
                    ),
                  );
                },
                child: Center(
                  child: Text(
                    'Item $index',
                    style: const TextStyle(color: Colors.white),
                  ),
                ),
              ),
            ),
          );
        },
      ),
    );
  }
}

class HeroDetailPage extends StatelessWidget {
  const HeroDetailPage({
    super.key,
    required this.itemIndex,
  });

  final int itemIndex;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Item $itemIndex')),
      body: Center(
        child: Hero(
          tag: 'item_$itemIndex',
          child: Material(
            color: Colors.blue,
            child: SizedBox(
              width: 200,
              height: 200,
              child: Center(
                child: Text(
                  'Item $itemIndex',
                  style: const TextStyle(
                    color: Colors.white,
                    fontSize: 24,
                  ),
                ),
              ),
            ),
          ),
        ),
      ),
    );
  }
}
```

## Submit

1. All animation types are working.
2. Interactive gestures respond to user actions.
3. Durations and curves are handled correctly.
4. Navigation works between screens.
5. Interactions provide real-time visual feedback.

✅ Done = Exercises 1–4 completed  
⭐ Bonus = Exercise 5 complete app structure completed
