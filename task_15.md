---
title: "Практическая работа №15: Идентификация и управление состоянием с помощью Keys во Flutter"
discipline: "Разработка мобильных приложений"
semester: 4
version: "2026.1"
status: "Active"
author: "Кафедра программной инженерии"
tags:
  [
    flutter,
    keys,
    valuekey,
    globalkey,
    uniquekey,
    pagestoragekey,
    reconciliation,
    state-management,
  ]
---

# Практическая работа: Ключи (Keys) во Flutter (Идентификация, Алгоритм сверки, Сохранение состояния, Reparenting)

> [!NOTE]
> **Цель работы:** Досконально изучить внутренний механизм идентификации элементов интерфейса во Flutter с помощью ключей (`Keys`). Исследовать алгоритм сверки деревьев (`Widget.canUpdate`), воспроизвести и устранить классический баг залипания состояния при перестановке и удалении элементов, освоить применение `ValueKey`, `ObjectKey`, `UniqueKey`, детально разобрать возможности и скрытые риски `GlobalKey` (доступ к State, вычисление геометрии и Reparenting), а также научиться сохранять позицию скролла через `PageStorageKey`.

---

## 📋 Содержание

1. [Внутренний механизм сверки: как Flutter сравнивает виджеты](#1-внутренний-механизм-сверки-как-flutter-сравнивает-виджеты)
2. [Тема 1. Локальные ключи: ValueKey и ObjectKey](#тема-1-локальные-ключи-valuekey-и-objectkey)
3. [Тема 2. Принудительное обновление: UniqueKey](#тема-2-принудительное-обновление-uniquekey)
4. [Тема 3. Глобальные ключи (GlobalKey): доступ к стейту, геометрия и Reparenting](#тема-3-глобальные-ключи-globalkey-доступ-к-стейту-геометрия-и-reparenting)
5. [Тема 4. Специализированные ключи: PageStorageKey и KeyedSubtree](#тема-4-специализированные-ключи-pagestoragekey-и-keyedsubtree)
6. [50 Смешанных заданий по работе с ключами (Keys Mastery)](#50-смешанных-заданий-по-работе-с-ключами)

---

## 1. Внутренний механизм сверки: как Flutter сравнивает виджеты

В основе алгоритма обновления дерева элементов лежит статический метод класса `Widget`:

```dart
static bool canUpdate(Widget oldWidget, Widget newWidget) {
  return oldWidget.runtimeType == newWidget.runtimeType
      && oldWidget.key == newWidget.key;
}
```

```dart

```

### Классический баг «Залипания состояния» (State-Bleed Bug)

Представим два одинаковых `StatefulWidget` цветных плашек, расположенных в `Row`:

- Плашка 1: Синяя (внутреннее состояние `State` хранит синий цвет).
- Плашка 2: Желтая (внутреннее состояние `State` хранит желтый цвет).

Когда пользователь удаляет первую плашку:

1. **Без ключей (`key == null`):** Flutter видит на нулевой позиции новый виджет того же типа `runtimeType`. Метод `canUpdate` возвращает `true`. Дерево элементов `Element Tree` **не уничтожается**, а старый `State` (с синим цветом) ошибочно связывается со вторым виджетом! Визуально желтая плашка становится синей.
2. **С ключами (`ValueKey`):** Метод `canUpdate` сравнивает ключи и возвращает `false`. Flutter уничтожает первый элемент и корректно переставляет второй элемент на новую позицию вместе с его родным состоянием.

```
       БЕЗ КЛЮЧЕЙ (Ошибка):                           С КЛЮЧАМИ (Корректно):
Widget Tree:    [ Плитка 2 (Желтая) ]         Widget Tree:    [ Плитка 2 (key: 2) ]
                      │                                             │
               canUpdate() == true                           canUpdate() == true
                      ▼                                             ▼
Element Tree:   [ Element 1 ]                 Element Tree:   [ Element 2 ]
                      │                                             │
State:          [ Синий цвет ❌ ]              State:          [ Желтый цвет ✅ ]
```

---

## Тема 1. Локальные ключи: ValueKey и ObjectKey

Локальные ключи (`LocalKey`) уникальны **в пределах одного родительского контейнера** (например, внутри одного `Column` или `ListView`).

### Различия между ValueKey и ObjectKey

- `ValueKey<T>(T value)`: Сравнивает ключи по значению примитива (число, строка, UUID). Идеально подходит для сущностей из базы данных с уникальным первичным ключом (`id`).
- `ObjectKey(Object value)`: Сравнивает ключи по идентичности самого экземпляра объекта или по переопределенному оператору `==`.

### Пример кода (Интерактивный список задач без багов)

```dart
import 'package:flutter/material.dart';

class TaskItem {
  final String id;
  final String title;
  TaskItem({required this.id, required this.title});
}

class TodoListScreen extends StatefulWidget {
  const TodoListScreen({super.key});

  @override
  State<TodoListScreen> createState() => _TodoListScreenState();
}

class _TodoListScreenState extends State<TodoListScreen> {
  final List<TaskItem> _tasks = [
    TaskItem(id: 'task_1', title: 'Купить молоко'),
    TaskItem(id: 'task_2', title: 'Сдать лабораторную работу'),
    TaskItem(id: 'task_3', title: 'Запустить сборку проекта'),
  ];

  void _removeTask(int index) {
    setState(() {
      _tasks.removeAt(index);
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Список задач с ValueKey')),
      body: ListView.builder(
        itemCount: _tasks.length,
        itemBuilder: (context, index) {
          final task = _tasks[index];
          // КРИТИЧЕСКИ ВАЖНО: Привязка уникального ключа к элементу!
          return TodoItemTile(
            key: ValueKey(task.id),
            task: task,
            onDelete: () => _removeTask(index),
          );
        },
      ),
    );
  }
}

class TodoItemTile extends StatefulWidget {
  final TaskItem task;
  final VoidCallback onDelete;

  const TodoItemTile({super.key, required this.task, required this.onDelete});

  @override
  State<TodoItemTile> createState() => _TodoItemTileState();
}

class _TodoItemTileState extends State<TodoItemTile> {
  bool _isChecked = false; // Собственное внутреннее состояние чекбокса

  @override
  Widget build(BuildContext context) {
    return ListTile(
      leading: Checkbox(
        value: _isChecked,
        onChanged: (val) => setState(() => _isChecked = val ?? false),
      ),
      title: Text(widget.task.title),
      trailing: IconButton(
        icon: const Icon(Icons.delete, color: Colors.red),
        onPressed: widget.onDelete,
      ),
    );
  }
}
```

### Задания для закрепления

1. **Воспроизведение бага:** Удалите `key: ValueKey(task.id)` из примера выше, отметьте галочкой первую задачу, удалите ее и зафиксируйте, как галочка перескочит на вторую задачу.

<img width="348" height="218" alt="image" src="https://github.com/user-attachments/assets/cfe5ca37-70af-4cd7-927b-60d217ae6fb5" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const TodoApp());

class TodoApp extends StatelessWidget {
  const TodoApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(title: 'Список задач', home: TodoListScreen());
  }
}

class TaskItem {
  final String id;
  final String title;
  TaskItem({required this.id, required this.title});
}

class TodoListScreen extends StatefulWidget {
  const TodoListScreen({super.key});

  @override
  State<TodoListScreen> createState() => _TodoListScreenState();
}

class _TodoListScreenState extends State<TodoListScreen> {
  final List<TaskItem> _tasks = [
    TaskItem(id: 'task_1', title: 'Купить молоко'),
    TaskItem(id: 'task_2', title: 'Сдать лабораторную работу'),
    TaskItem(id: 'task_3', title: 'Запустить сборку проекта'),
  ];

  void _removeTask(int index) {
    setState(() {
      _tasks.removeAt(index);
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Список задач с ValueKey')),
      body: ListView.builder(
        itemCount: _tasks.length,
        itemBuilder: (context, index) {
          final task = _tasks[index];
          // КРИТИЧЕСКИ ВАЖНО: Привязка уникального ключа к элементу!
          return TodoItemTile(
            //key: ValueKey(task.id),
            task: task,
            onDelete: () => _removeTask(index),
          );
        },
      ),
    );
  }
}

class TodoItemTile extends StatefulWidget {
  final TaskItem task;
  final VoidCallback onDelete;

  const TodoItemTile({super.key, required this.task, required this.onDelete});

  @override
  State<TodoItemTile> createState() => _TodoItemTileState();
}

class _TodoItemTileState extends State<TodoItemTile> {
  bool _isChecked = false; // Собственное внутреннее состояние чекбокса

  @override
  Widget build(BuildContext context) {
    return ListTile(
      leading: Checkbox(
        value: _isChecked,
        onChanged: (val) => setState(() => _isChecked = val ?? false),
      ),
      title: Text(widget.task.title),
      trailing: IconButton(
        icon: const Icon(Icons.delete, color: Colors.red),
        onPressed: widget.onDelete,
      ),
    );
  }
}
```

2. **Использование ObjectKey:** Замените `ValueKey(task.id)` на `ObjectKey(task)` и проверьте корректность работы при мутации свойств объекта.

<img width="329" height="146" alt="image" src="https://github.com/user-attachments/assets/3332ddf6-6dc0-47ae-9c01-bdfd40658288" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const TodoApp());

class TodoApp extends StatelessWidget {
  const TodoApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(title: 'Список задач', home: TodoListScreen());
  }
}

class TaskItem {
  final String id;
  final String title;
  TaskItem({required this.id, required this.title});
}

class TodoListScreen extends StatefulWidget {
  const TodoListScreen({super.key});

  @override
  State<TodoListScreen> createState() => _TodoListScreenState();
}

class _TodoListScreenState extends State<TodoListScreen> {
  final List<TaskItem> _tasks = [
    TaskItem(id: 'task_1', title: 'Купить молоко'),
    TaskItem(id: 'task_2', title: 'Сдать лабораторную работу'),
    TaskItem(id: 'task_3', title: 'Запустить сборку проекта'),
  ];

  void _removeTask(int index) {
    setState(() {
      _tasks.removeAt(index);
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Список задач с ValueKey')),
      body: ListView.builder(
        itemCount: _tasks.length,
        itemBuilder: (context, index) {
          final task = _tasks[index];
          // КРИТИЧЕСКИ ВАЖНО: Привязка уникального ключа к элементу!
          return TodoItemTile(
            key: ObjectKey(task),
            task: task,
            onDelete: () => _removeTask(index),
          );
        },
      ),
    );
  }
}

class TodoItemTile extends StatefulWidget {
  final TaskItem task;
  final VoidCallback onDelete;

  const TodoItemTile({super.key, required this.task, required this.onDelete});

  @override
  State<TodoItemTile> createState() => _TodoItemTileState();
}

class _TodoItemTileState extends State<TodoItemTile> {
  bool _isChecked = false; // Собственное внутреннее состояние чекбокса

  @override
  Widget build(BuildContext context) {
    return ListTile(
      leading: Checkbox(
        value: _isChecked,
        onChanged: (val) => setState(() => _isChecked = val ?? false),
      ),
      title: Text(widget.task.title),
      trailing: IconButton(
        icon: const Icon(Icons.delete, color: Colors.red),
        onPressed: widget.onDelete,
      ),
    );
  }
}
```

3. **Список с перетаскиванием (ReorderableListView):** Сделайте список из 5 пунктов с `ReorderableListView`, где у каждой строки есть `ValueKey`, и поменяйте элементы местами.

<img width="338" height="268" alt="image" src="https://github.com/user-attachments/assets/1ca3bc34-8fac-43be-9d76-ad1fd684ed78" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const TodoApp());

class TodoApp extends StatelessWidget {
  const TodoApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(title: 'Список задач', home: TodoListScreen());
  }
}

class TaskItem {
  final String id;
  final String title;
  TaskItem({required this.id, required this.title});
}

class TodoListScreen extends StatefulWidget {
  const TodoListScreen({super.key});

  @override
  State<TodoListScreen> createState() => _TodoListScreenState();
}

class _TodoListScreenState extends State<TodoListScreen> {
  final List<TaskItem> _tasks = [
    TaskItem(id: 'task_1', title: 'Купить молоко'),
    TaskItem(id: 'task_2', title: 'Сдать лабораторную работу'),
    TaskItem(id: 'task_3', title: 'Запустить сборку проекта'),
    TaskItem(id: 'task_4', title: 'Поесть'),
    TaskItem(id: 'task_5', title: 'Погулять'),
  ];

  void _removeTask(int index) {
    setState(() {
      _tasks.removeAt(index);
    });
  }

  void _onReorder(int oldIndex, int newIndex) {
    setState(() {
      if (newIndex > oldIndex) newIndex -= 1;
      final item = _tasks.removeAt(oldIndex);
      _tasks.insert(newIndex, item);
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Список задач с ValueKey')),
      body: ReorderableListView.builder(
        itemCount: _tasks.length,
        onReorder: _onReorder,
        itemBuilder: (context, index) {
          final task = _tasks[index];
          return TodoItemTile(
            key: ValueKey(task.id),
            task: task,
            onDelete: () => _removeTask(index),
          );
        },
      ),
    );
  }
}

class TodoItemTile extends StatefulWidget {
  final TaskItem task;
  final VoidCallback onDelete;

  const TodoItemTile({super.key, required this.task, required this.onDelete});

  @override
  State<TodoItemTile> createState() => _TodoItemTileState();
}

class _TodoItemTileState extends State<TodoItemTile> {
  bool _isChecked = false; // Собственное внутреннее состояние чекбокса

  @override
  Widget build(BuildContext context) {
    return ListTile(
      leading: Checkbox(
        value: _isChecked,
        onChanged: (val) => setState(() => _isChecked = val ?? false),
      ),
      title: Text(widget.task.title),
      trailing: IconButton(
        icon: const Icon(Icons.delete, color: Colors.red),
        onPressed: widget.onDelete,
      ),
    );
  }
}
```
4. **Фильтрация с сохранением стейта:** Реализуйте поле поиска, фильтрующее задачи в реальном времени, проверив сохранение состояния чекбоксов у оставшихся элементов.

<img width="331" height="312" alt="image" src="https://github.com/user-attachments/assets/fb87e6a4-0edd-47a6-87b7-eaeb8017dbc5" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const TodoApp());

class TodoApp extends StatelessWidget {
  const TodoApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      title: 'Список задач',
      home: TodoListScreen(),
    );
  }
}

class TaskItem {
  final String id;
  final String title;
  TaskItem({required this.id, required this.title});
}

class TodoListScreen extends StatefulWidget {
  const TodoListScreen({super.key});

  @override
  State<TodoListScreen> createState() => _TodoListScreenState();
}

class _TodoListScreenState extends State<TodoListScreen> {
  final List<TaskItem> _tasks = [
    TaskItem(id: 'task_1', title: 'Купить молоко'),
    TaskItem(id: 'task_2', title: 'Сдать лабораторную работу'),
    TaskItem(id: 'task_3', title: 'Запустить сборку проекта'),
    TaskItem(id: 'task_4', title: 'Поесть'),
    TaskItem(id: 'task_5', title: 'Погулять'),
  ];

  String _query = '';

  List<TaskItem> get _filteredTasks {
    if (_query.isEmpty) return _tasks;
    return _tasks
        .where((t) => t.title.toLowerCase().contains(_query.toLowerCase()))
        .toList();
  }

  void _removeTask(TaskItem task) {
    setState(() {
      _tasks.remove(task);
    });
  }

  void _onReorder(int oldIndex, int newIndex) {
    setState(() {
      if (newIndex > oldIndex) newIndex -= 1;
      final item = _filteredTasks[oldIndex];
      final realIndex = _tasks.indexOf(item);
      _tasks.removeAt(realIndex);
      _tasks.insert(realIndex + (newIndex - oldIndex), item);
    });
  }

  @override
  Widget build(BuildContext context) {
    final visibleTasks = _filteredTasks;

    return Scaffold(
      appBar: AppBar(title: const Text('Список задач с ValueKey')),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(12),
            child: TextField(
              onChanged: (value) => setState(() => _query = value),
              decoration: const InputDecoration(
                labelText: 'Поиск задач',
                prefixIcon: Icon(Icons.search),
                border: OutlineInputBorder(),
                isDense: true,
              ),
            ),
          ),
          Expanded(
            child: visibleTasks.isEmpty
                ? const Center(child: Text('Ничего не найдено'))
                : ReorderableListView.builder(
                    itemCount: visibleTasks.length,
                    onReorder: _onReorder,
                    itemBuilder: (context, index) {
                      final task = visibleTasks[index];
                      return TodoItemTile(
                        key: ValueKey(task.id),
                        task: task,
                        onDelete: () => _removeTask(task),
                      );
                    },
                  ),
          ),
        ],
      ),
    );
  }
}

class TodoItemTile extends StatefulWidget {
  final TaskItem task;
  final VoidCallback onDelete;

  const TodoItemTile({super.key, required this.task, required this.onDelete});

  @override
  State<TodoItemTile> createState() => _TodoItemTileState();
}

class _TodoItemTileState extends State<TodoItemTile> {
  bool _isChecked = false;

  @override
  Widget build(BuildContext context) {
    return ListTile(
      leading: Checkbox(
        value: _isChecked,
        onChanged: (val) => setState(() => _isChecked = val ?? false),
      ),
      title: Text(widget.task.title),
      trailing: IconButton(
        icon: const Icon(Icons.delete, color: Colors.red),
        onPressed: widget.onDelete,
      ),
    );
  }
}
```
5. **Анимация удаления элемента (AnimatedList):** Примените `ValueKey` внутри виджета `AnimatedList` при вызове метода `removeItem()`.

<img width="333" height="257" alt="image" src="https://github.com/user-attachments/assets/4d2eac35-44a7-4d53-bf2a-f968862bcc83" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const TodoApp());

class TodoApp extends StatelessWidget {
  const TodoApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      title: 'Список задач',
      home: TodoListScreen(),
    );
  }
}

class TaskItem {
  final String id;
  final String title;
  TaskItem({required this.id, required this.title});
}

class TodoListScreen extends StatefulWidget {
  const TodoListScreen({super.key});

  @override
  State<TodoListScreen> createState() => _TodoListScreenState();
}

class _TodoListScreenState extends State<TodoListScreen> {
  final List<TaskItem> _tasks = [
    TaskItem(id: 'task_1', title: 'Купить молоко'),
    TaskItem(id: 'task_2', title: 'Сдать лабораторную'),
    TaskItem(id: 'task_3', title: 'Запустить сборку'),
    TaskItem(id: 'task_4', title: 'Поесть'),
    TaskItem(id: 'task_5', title: 'Погулять'),
  ];

  final GlobalKey<AnimatedListState> _listKey = GlobalKey<AnimatedListState>();

  void _removeTask(int index) {
    if (index < 0 || index >= _tasks.length) return;

    final task = _tasks[index]; // сохраняем ДО изменения списка

    _listKey.currentState!.removeItem(
      index,
      (context, animation) {
        return SizeTransition(
          sizeFactor: animation,
          child: FadeTransition(
            opacity: animation,
            child: TodoItemTile(
              key: ValueKey(task.id),
              task: task,
              // onDelete больше не required — его можно вообще не передавать
            ),
          ),
        );
      },
      duration: const Duration(milliseconds: 300),
    );

    setState(() {
      _tasks.removeAt(index);
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Список задач')),
      body: AnimatedList(
        key: _listKey,
        initialItemCount: _tasks.length,
        itemBuilder: (context, index, animation) {
          final task = _tasks[index];
          return SizeTransition(
            sizeFactor: animation,
            child: TodoItemTile(
              key: ValueKey(task.id),
              task: task,
              onDelete: () => _removeTask(index),
            ),
          );
        },
      ),
    );
  }
}

class TodoItemTile extends StatefulWidget {
  final TaskItem task;
  final VoidCallback? onDelete; // теперь необязательный

  const TodoItemTile({super.key, required this.task, this.onDelete});

  @override
  State<TodoItemTile> createState() => _TodoItemTileState();
}

class _TodoItemTileState extends State<TodoItemTile> {
  bool _isChecked = false;

  @override
  Widget build(BuildContext context) {
    return ListTile(
      leading: Checkbox(
        value: _isChecked,
        onChanged: (val) => setState(() => _isChecked = val ?? false),
      ),
      title: Text(widget.task.title),
      trailing: widget.onDelete != null
          ? IconButton(
              icon: const Icon(Icons.delete, color: Colors.red),
              onPressed: widget.onDelete,
            )
          : null,
    );
  }
}
```
---

## Тема 2. Принудительное обновление: UniqueKey

`UniqueKey` генерирует глобально уникальный идентификатор при каждом вызове своего конструктора (`UniqueKey() != UniqueKey()`).

### Когда применяется UniqueKey?

Когда требуется **принудительно уничтожить старый `Element` и его `State`**, создав виджет абсолютно с нуля.

### Типичные сценарии:

1. **Перезапуск сложной анимации:** Принудительный сброс анимационных контроллеров.
2. **Сброс формы или внутреннего состояния:** Например, перезагрузка видеоплеера или камеры.
3. **Обновление картинки из сети:** Принудительное заставление Flutter заново вызвать конструктор провайдера и метод `initState()`.

```dart
class ResetWidgetDemo extends StatefulWidget {
  const ResetWidgetDemo({super.key});

  @override
  State<ResetWidgetDemo> createState() => _ResetWidgetDemoState();
}

class _ResetWidgetDemoState extends State<ResetWidgetDemo> {
  Key _widgetKey = UniqueKey();

  void _restartComponent() {
    setState(() {
      // Генерация нового ключа принудительно уничтожает старый State
      // и заново вызывает initState() у дочернего виджета!
      _widgetKey = UniqueKey();
    });
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        HeavyInternalStateWidget(key: _widgetKey),
        ElevatedButton(
          onPressed: _restartComponent,
          child: const Text('Сбросить компонент с нуля'),
        ),
      ],
    );
  }
}

class HeavyInternalStateWidget extends StatefulWidget {
  const HeavyInternalStateWidget({super.key});

  @override
  State<HeavyInternalStateWidget> createState() => _HeavyInternalStateWidgetState();
}

class _HeavyInternalStateWidgetState extends State<HeavyInternalStateWidget> {
  late DateTime _initTime;

  @override
  void initState() {
    super.initState();
    _initTime = DateTime.now();
    print('Стейт инициализирован заново: $_initTime');
  }

  @override
  Widget build(BuildContext context) {
    return Text('Время старта стейта: $_initTime');
  }
}
```

### Задания для закрепления

1. **Сброс секундомера:** Создайте виджет таймера и сбросьте его текущие секунды в ноль нажатием внешней кнопки через замену `UniqueKey`.

<img width="329" height="714" alt="image" src="https://github.com/user-attachments/assets/895542e5-b866-4878-b671-4f2cd79f06bc" />

```dart
// lib/main_stopwatch.dart
import 'dart:async';
import 'package:flutter/material.dart';

void main() => runApp(const StopwatchApp());

class StopwatchApp extends StatelessWidget {
  const StopwatchApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: StopwatchPage(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class StopwatchPage extends StatefulWidget {
  const StopwatchPage({super.key});

  @override
  State<StopwatchPage> createState() => _StopwatchPageState();
}

class _StopwatchPageState extends State<StopwatchPage> {
  Key _stopwatchKey = UniqueKey();
  int _resets = 0;

  void _reset() {
    setState(() {
      _stopwatchKey = UniqueKey();
      _resets++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Сброс секундомера')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            const Text('Секундомер (внутренний State)'),
            const SizedBox(height: 16),
            StopwatchWidget(key: _stopwatchKey),
            const SizedBox(height: 24),
            FilledButton.icon(
              onPressed: _reset,
              icon: const Icon(Icons.restart_alt),
              label: const Text('Сбросить через UniqueKey'),
            ),
            Text('Сбросов: $_resets'),
          ],
        ),
      ),
    );
  }
}

class StopwatchWidget extends StatefulWidget {
  const StopwatchWidget({super.key});

  @override
  State<StopwatchWidget> createState() => _StopwatchWidgetState();
}

class _StopwatchWidgetState extends State<StopwatchWidget> {
  int _seconds = 0;
  Timer? _timer;

  @override
  void initState() {
    super.initState();
    _timer = Timer.periodic(const Duration(seconds: 1), (_) {
      if (mounted) setState(() => _seconds++);
    });
  }

  @override
  void dispose() {
    _timer?.cancel();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Text(
      '$_seconds с', // интерполяция: значение подставляется каждую секунду
      style: Theme.of(context).textTheme.displayLarge,
    );
  }
}
```
2. **Перезапуск AnimatedSwitcher:** Оберните смену иконки в `AnimatedSwitcher`, передавая `UniqueKey()` при каждом нажатии для запуска анимации вращения.

<img width="331" height="712" alt="image" src="https://github.com/user-attachments/assets/649a73a6-8fcb-487e-bf7a-c6ee49f9f0fa" />

```dart
// lib/main_animated_switcher.dart
import 'package:flutter/material.dart';

void main() => runApp(const AnimatedSwitcherApp());

class AnimatedSwitcherApp extends StatelessWidget {
  const AnimatedSwitcherApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: const AnimatedSwitcherPage(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class AnimatedSwitcherPage extends StatefulWidget {
  const AnimatedSwitcherPage({super.key});

  @override
  State<AnimatedSwitcherPage> createState() => _AnimatedSwitcherPageState();
}

class _AnimatedSwitcherPageState extends State<AnimatedSwitcherPage> {
  bool _isPlaying = false;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('AnimatedSwitcher + UniqueKey')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            const Text('Тапните по иконке — анимация запустится заново'),
            const SizedBox(height: 16),
            GestureDetector(
              onTap: () => setState(() => _isPlaying = !_isPlaying),
              child: AnimatedSwitcher(
                duration: const Duration(milliseconds: 600),
                transitionBuilder: (child, animation) => RotationTransition(
                  turns: Tween<double>(begin: 0, end: 0.5).animate(animation),
                  child: child,
                ),
                child: Icon(
                  _isPlaying ? Icons.pause_circle : Icons.play_circle,
                  key: UniqueKey(), // Новый ключ = новый ребёнок = новая анимация
                  size: 120,
                  color: Theme.of(context).colorScheme.primary,
                ),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```
3. **Очистка поля ввода без контроллера:** Продемонстрируйте очистку текста в стандартном `TextField` без `TextEditingController` путем смены ключа `UniqueKey`.

м<img width="332" height="711" alt="image" src="https://github.com/user-attachments/assets/f98ce234-9cca-47a1-8f5f-c2bc2df9a5b9" />

```dart
// lib/main_textfield_clear.dart
import 'package:flutter/material.dart';

void main() => runApp(const TextFieldClearApp());

class TextFieldClearApp extends StatelessWidget {
  const TextFieldClearApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: const TextFieldClearPage(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class TextFieldClearPage extends StatefulWidget {
  const TextFieldClearPage({super.key});

  @override
  State<TextFieldClearPage> createState() => _TextFieldClearPageState();
}

class _TextFieldClearPageState extends State<TextFieldClearPage> {
  Key _fieldKey = UniqueKey();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('TextField без контроллера')),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            TextField(
              key: _fieldKey,
              decoration: const InputDecoration(
                labelText: 'Текст без TextEditingController',
                border: OutlineInputBorder(),
              ),
            ),
            const SizedBox(height: 16),
            FilledButton.tonal(
              onPressed: () => setState(() => _fieldKey = UniqueKey()),
              child: const Text('Очистить (смена ключа)'),
            ),
            const SizedBox(height: 16),
            const Text(
              'Смена ключа пересоздаёт виджет и сбрасывает его внутреннее состояние.',
              textAlign: TextAlign.center,
              style: TextStyle(color: Colors.grey),
            ),
          ],
        ),
      ),
    );
  }
}
```
4. **Сравнение производительности:** Замерьте время перерисовки списка при использовании статических `ValueKey` против постоянной генерации `UniqueKey()` на каждом вызове `build()` (почему так делать нельзя).


<img width="328" height="706" alt="image" src="https://github.com/user-attachments/assets/1f06580e-0354-4b55-8f7f-4fe0b943c482" />

```dart
// lib/main_perf_compare.dart
import 'package:flutter/material.dart';

void main() => runApp(const PerfCompareApp());

class PerfCompareApp extends StatelessWidget {
  const PerfCompareApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: PerfComparePage(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class PerfComparePage extends StatelessWidget {
  const PerfComparePage({super.key});

  @override
  Widget build(BuildContext context) {
    return ListView(
      padding: const EdgeInsets.all(12),
      children: [
        const PerfListDemo(useUniqueKeys: false, title: 'ValueKey (стабильные ключи)'),
        const SizedBox(height: 12),
        const PerfListDemo(useUniqueKeys: true, title: 'UniqueKey() в build()'),
        const SizedBox(height: 12),
        Card(
          child: Padding(
            padding: const EdgeInsets.all(12),
            child: Text(
              'Нажмите «Перерисовать» и сравните: слева счётчики нажатий сохраняются, '
              'справа — сбрасываются при каждой перерисовке.',
              style: Theme.of(context).textTheme.bodySmall,
            ),
          ),
        ),
      ],
    );
  }
}

class PerfListDemo extends StatefulWidget {
  final bool useUniqueKeys;
  final String title;

  const PerfListDemo({super.key, required this.useUniqueKeys, required this.title});

  @override
  State<PerfListDemo> createState() => _PerfListDemoState();
}

class _PerfListDemoState extends State<PerfListDemo> {
  int _rebuilds = 0;

  @override
  Widget build(BuildContext context) {
    final items = <Widget>[
      for (var i = 0; i < 150; i++)
        PerfItem(
          key: widget.useUniqueKeys ? UniqueKey() : ValueKey('perf_$i'),
          label: 'Элемент $i',
        ),
    ];

    return Card(
      child: Padding(
        padding: const EdgeInsets.all(12),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Row(
              children: [
                Expanded(
                  child: Text(widget.title, style: Theme.of(context).textTheme.titleMedium),
                ),
                FilledButton.tonal(
                  onPressed: () => setState(() => _rebuilds++),
                  child: const Text('Перерисовать'),
                ),
              ],
            ),
            Text('Перерисовок: $_rebuilds'),
            const SizedBox(height: 8),
            SizedBox(height: 220, child: ListView(children: items)),
          ],
        ),
      ),
    );
  }
}

class PerfItem extends StatefulWidget {
  final String label;

  const PerfItem({super.key, required this.label});

  @override
  State<PerfItem> createState() => _PerfItemState();
}

class _PerfItemState extends State<PerfItem> {
  int _taps = 0;

  @override
  Widget build(BuildContext context) {
    return ListTile(
      dense: true,
      title: Text('${widget.label} — нажатий: $_taps'),
      onTap: () => setState(() => _taps++),
      trailing: const Icon(Icons.touch_app, size: 18),
    );
  }
}
```
5. **Сброс видеоплеера:** Смоделируйте компонент воспроизведения с перезапуском сессии через генерацию уникального ключа.

<img width="326" height="710" alt="image" src="https://github.com/user-attachments/assets/f878e3f3-847c-466f-bcf7-0a827751f8f1" />

```dart
// lib/main_video_reset.dart
import 'dart:async';
import 'package:flutter/material.dart';

void main() => runApp(const VideoResetApp());

class VideoResetApp extends StatelessWidget {
  const VideoResetApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: const VideoResetPage(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class VideoResetPage extends StatefulWidget {
  const VideoResetPage({super.key});

  @override
  State<VideoResetPage> createState() => _VideoResetPageState();
}

class _VideoResetPageState extends State<VideoResetPage> {
  Key _playerKey = UniqueKey();
  int _sessions = 1;

  void _restartSession() {
    setState(() {
      _playerKey = UniqueKey();
      _sessions++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Сброс видеоплеера')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('Сессия №\$_sessions'),
            const SizedBox(height: 12),
            SizedBox(width: 320, child: FakeVideoPlayer(key: _playerKey)),
            const SizedBox(height: 16),
            FilledButton.icon(
              onPressed: _restartSession,
              icon: const Icon(Icons.refresh),
              label: const Text('Перезапустить сессию'),
            ),
          ],
        ),
      ),
    );
  }
}

class FakeVideoPlayer extends StatefulWidget {
  const FakeVideoPlayer({super.key});

  @override
  State<FakeVideoPlayer> createState() => _FakeVideoPlayerState();
}

class _FakeVideoPlayerState extends State<FakeVideoPlayer> {
  bool _playing = false;
  int _position = 0;
  Timer? _timer;

  void _toggle() {
    _timer?.cancel();
    setState(() => _playing = !_playing);
    if (_playing) {
      _timer = Timer.periodic(const Duration(seconds: 1), (_) {
        if (mounted) setState(() => _position = (_position + 1) % 100);
      });
    }
  }

  @override
  void dispose() {
    _timer?.cancel();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Container(
          height: 140,
          color: Colors.black87,
          alignment: Alignment.center,
          child: Text(
            '\$_position с / 100 с',
            style: const TextStyle(color: Colors.white, fontSize: 20),
          ),
        ),
        LinearProgressIndicator(value: _position / 100),
        IconButton(
          iconSize: 40,
          icon: Icon(_playing ? Icons.pause_circle : Icons.play_circle),
          onPressed: _toggle,
        ),
      ],
    );
  }
}
```

---

## Тема 3. Глобальные ключи (GlobalKey): доступ к стейту, геометрия и Reparenting

`GlobalKey` уникален для **всего приложения целиком**. Он регистрируется в глобальном реестре Flutter.

### Три суперсилы GlobalKey:

1. **Доступ к объекту State из любой точки дерева:** Например, вызов валидации формы `formKey.currentState!.validate()`.
2. **Вычисление абсолютных экранных координат и размеров:** Доступ к низкоуровневому объекту `RenderBox` через `key.currentContext`.
3. **Reparenting (Перемещение поддерева):** Перемещение виджета вместе с его живым состоянием из одного родительского контейнера в другой без вызова `dispose()`.

### Пример вычисления точных экранных координат виджета

```dart
import 'package:flutter/material.dart';

class TargetCoordinatesWidget extends StatelessWidget {
  final GlobalKey _buttonKey = GlobalKey();

  TargetCoordinatesWidget({super.key});

  void _printCoordinates() {
    // 1. Получаем BuildContext через GlobalKey
    final context = _buttonKey.currentContext;
    if (context != null) {
      // 2. Находим RenderObject в дереве рендеринга
      final renderBox = context.findRenderObject() as RenderBox?;
      if (renderBox != null) {
        // 3. Вычисляем абсолютные координаты левого верхнего угла относительно экрана
        final offset = renderBox.localToGlobal(Offset.zero);
        final size = renderBox.size;
        print('Координаты кнопки: X=${offset.dx}, Y=${offset.dy}');
        print('Размеры кнопки: Ширина=${size.width}, Высота=${size.height}');
      }
    }
  }

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          ElevatedButton(
            key: _buttonKey, // Привязка GlobalKey
            onPressed: _printCoordinates,
            child: const Text('Вычислить координаты кнопки'),
          ),
        ],
      ),
    );
  }
}
```

### Механизм Reparenting (Перемещение между контейнерами)

```dart
class ReparentingDemo extends StatefulWidget {
  const ReparentingDemo({super.key});

  @override
  State<ReparentingDemo> createState() => _ReparentingDemoState();
}

class _ReparentingDemoState extends State<ReparentingDemo> {
  // Ключ сохраняет State видеоплеера живым при смене родителя!
  final GlobalKey _playerKey = GlobalKey();
  bool _isExpanded = false;

  @override
  Widget build(BuildContext context) {
    final playerWidget = VideoPlayerPlaceholder(key: _playerKey);

    return Scaffold(
      body: Column(
        children: [
          if (!_isExpanded) playerWidget, // Виджет в верхней части экрана
          const Spacer(),
          if (_isExpanded) playerWidget, // Виджет переехал в нижнюю часть экрана!
          ElevatedButton(
            onPressed: () => setState(() => _isExpanded = !_isExpanded),
            child: const Text('Переместить плеер'),
          ),
        ],
      ),
    );
  }
}

class VideoPlayerPlaceholder extends StatefulWidget {
  const VideoPlayerPlaceholder({super.key});

  @override
  State<VideoPlayerPlaceholder> createState() => _VideoPlayerPlaceholderState();
}

class _VideoPlayerPlaceholderState extends State<VideoPlayerPlaceholder> {
  int _secondsPlayed = 0;

  @override
  Widget build(BuildContext context) {
    return Container(
      color: Colors.black,
      padding: const EdgeInsets.all(16),
      child: Text(
        'Воспроизведение: $_secondsPlayed сек (State НЕ сбросился!)',
        style: const TextStyle(color: Colors.white),
      ),
    );
  }
}
```

> [!WARNING]
> **Цена GlobalKey:** Глобальный ключ требует обхода всего дерева элементов для поддержания уникальности. Никогда не создавайте сотни `GlobalKey` внутри списков `ListView.builder` — это вызовет катастрофическое падение производительности.

### Задания для закрепления

1. **Валидация формы регистрации:** Создайте форму из трех полей с валидацией через `final _formKey = GlobalKey<FormState>()`.

<img width="328" height="719" alt="image" src="https://github.com/user-attachments/assets/c428153e-59d9-46f7-bfaa-9eeda7557b90" />

```dart
// lib/main_form.dart
import 'package:flutter/material.dart';

void main() => runApp(const FormApp());

class FormApp extends StatelessWidget {
  const FormApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: RegistrationPage(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class RegistrationPage extends StatefulWidget {
  const RegistrationPage({super.key});

  @override
  State<RegistrationPage> createState() => _RegistrationPageState();
}

class _RegistrationPageState extends State<RegistrationPage> {
  final _formKey = GlobalKey<FormState>();
  final _emailController = TextEditingController();
  final _passwordController = TextEditingController();
  final _repeatController = TextEditingController();
  bool _agreed = false;
  String? _result;

  @override
  void dispose() {
    _emailController.dispose();
    _passwordController.dispose();
    _repeatController.dispose();
    super.dispose();
  }

  void _submit() {
    // validate() запускает валидаторы всех полей формы и возвращает true,
    // если все прошли проверку
    if (_formKey.currentState!.validate()) {
      setState(() {
        _result = 'Регистрация: ${_emailController.text}';
      });
    } else {
      setState(() => _result = null);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Регистрация')),
      body: SingleChildScrollView(
        padding: const EdgeInsets.all(16),
        child: Form(
          key: _formKey,
          child: Column(
            children: [
              TextFormField(
                controller: _emailController,
                decoration: const InputDecoration(
                  labelText: 'Email', border: OutlineInputBorder()),
                keyboardType: TextInputType.emailAddress,
                validator: (value) {
                  if (value == null || value.isEmpty) return 'Введите email';
                  final pattern = RegExp(r'^[\w.+-]+@[\w-]+\.[\w.]+$');
                  if (!pattern.hasMatch(value)) return 'Некорректный email';
                  return null;
                },
              ),
              const SizedBox(height: 12),
              TextFormField(
                controller: _passwordController,
                obscureText: true,
                decoration: const InputDecoration(
                  labelText: 'Пароль', border: OutlineInputBorder()),
                validator: (value) {
                  if (value == null || value.length < 6) {
                    return 'Минимум 6 символов';
                  }
                  return null;
                },
              ),
              const SizedBox(height: 12),
              TextFormField(
                controller: _repeatController,
                obscureText: true,
                decoration: const InputDecoration(
                  labelText: 'Повторите пароль', border: OutlineInputBorder()),
                validator: (value) {
                  if (value != _passwordController.text) {
                    return 'Пароли не совпадают';
                  }
                  return null;
                },
              ),
              const SizedBox(height: 8),
              CheckboxListTile(
                value: _agreed,
                onChanged: (v) => setState(() => _agreed = v ?? false),
                title: const Text('Согласен с условиями'),
              ),
              const SizedBox(height: 8),
              FilledButton(
                // _agreed не даёт отправить форму без чекбокса —
                // форма валидна, но сабмит заблокирован
                onPressed: _agreed ? _submit : null,
                child: const Text('Зарегистрироваться'),
              ),
              if (_result != null)
                Padding(
                  padding: const EdgeInsets.only(top: 16),
                  child: Text(_result!,
                      style: const TextStyle(color: Colors.green)),
                ),
            ],
          ),
        ),
      ),
    );
  }
}
```
2. **Всплывающая подсказка (Coach Mark):** Вычислите координаты кнопки через `GlobalKey` и отобразите подсказку с указателем точно над ней.

<img width="324" height="717" alt="image" src="https://github.com/user-attachments/assets/e7eda37d-4da5-49b7-abd2-bd6fb00b03e2" />

```dart
// lib/main_coach_mark.dart
import 'package:flutter/material.dart';

void main() => runApp(const CoachMarkApp());

class CoachMarkApp extends StatelessWidget {
  const CoachMarkApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: CoachMarkPage(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class CoachMarkPage extends StatefulWidget {
  const CoachMarkPage({super.key});

  @override
  State<CoachMarkPage> createState() => _CoachMarkPageState();
}

class _CoachMarkPageState extends State<CoachMarkPage> {
  final _buttonKey = GlobalKey();

  void _showCoachMark() {
    final renderBox =
        _buttonKey.currentContext?.findRenderObject() as RenderBox?;
    if (renderBox == null) return;
    final position = renderBox.localToGlobal(Offset.zero);
    final rect = position & renderBox.size;

    showGeneralDialog(
      context: context,
      barrierDismissible: true,
      barrierLabel: 'Закрыть',
      pageBuilder: (_, __, ___) => CoachMarkOverlay(buttonRect: rect),
      transitionDuration: const Duration(milliseconds: 250),
      // Правильное имя параметра — transitionBuilder (без "s")
      transitionBuilder: (_, animation, __, child) =>
          FadeTransition(opacity: animation, child: child),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Coach Mark')),
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            const Text('Демо-экран с несколькими элементами'),
            const SizedBox(height: 24),
            OutlinedButton(onPressed: () {}, child: const Text('Другая кнопка')),
            const SizedBox(height: 24),
            FilledButton.icon(
              key: _buttonKey,
              onPressed: _showCoachMark,
              icon: const Icon(Icons.help),
              label: const Text('Что это?'),
            ),
          ],
        ),
      ),
    );
  }
}

class CoachMarkOverlay extends StatelessWidget {
  final Rect buttonRect;

  const CoachMarkOverlay({super.key, required this.buttonRect});

  @override
  Widget build(BuildContext context) {
    final size = MediaQuery.of(context).size;
    const tipWidth = 260.0;
    final left = (buttonRect.center.dx - tipWidth / 2)
        .clamp(12.0, size.width - tipWidth - 12.0);
    final top = buttonRect.top - 130;

    return Material(
      color: Colors.black54,
      child: Stack(
        children: [
          Positioned(
            left: left,
            top: top,
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Container(
                  width: tipWidth,
                  padding: const EdgeInsets.all(16),
                  decoration: BoxDecoration(
                    color: Colors.white,
                    borderRadius: BorderRadius.circular(12),
                  ),
                  child: const Text(
                    'Это кнопка «Что это?». Нажмите её, чтобы узнать больше о приложении.',
                    style: TextStyle(color: Colors.black87),
                  ),
                ),
                CustomPaint(
                  size: const Size(20, 12),
                  painter: _TrianglePainter(
                    dx: (buttonRect.center.dx - left - 10).clamp(0.0, tipWidth - 20),
                  ),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}

class _TrianglePainter extends CustomPainter {
  final double dx;

  _TrianglePainter({required this.dx});

  @override
  void paint(Canvas canvas, Size size) {
    final path = Path()
      ..moveTo(dx, size.height)
      ..lineTo(dx + size.width, size.height)
      ..lineTo(dx + size.width / 2, 0)
      ..close();
    canvas.drawPath(path, Paint()..color = Colors.white);
  }

  @override
  bool shouldRepaint(covariant _TrianglePainter oldDelegate) =>
      oldDelegate.dx != dx;
}
```
3. **Перемещение между Row и Column:** Напишите виджет, который по кнопке перемещает счетчик из горизонтальной строки в вертикальную колонку без потери числа накликанных очков.

<img width="328" height="713" alt="image" src="https://github.com/user-attachments/assets/07a48753-46e3-4301-9ce5-198774bd34b5" />

```dart
// lib/main_move_counter.dart
import 'package:flutter/material.dart';

void main() => runApp(const MoveCounterApp());

class MoveCounterApp extends StatelessWidget {
  const MoveCounterApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: MoveCounterPage(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class MoveCounterPage extends StatefulWidget {
  const MoveCounterPage({super.key});

  @override
  State<MoveCounterPage> createState() => _MoveCounterPageState();
}

class _MoveCounterPageState extends State<MoveCounterPage> {
  bool _isRow = true;

  @override
  Widget build(BuildContext context) {
    final counter = TapCounter(
      key: GlobalKey(), // один и тот же экземпляр ключа => один и тот же State
    );

    return Scaffold(
      appBar: AppBar(title: const Text('Перемещение с GlobalKey')),
      body: Center(
        child: _isRow
            ? Row(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [counter, const SizedBox(width: 24), const Text('← в строке')],
              )
            : Column(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [counter, const Text('↑ в колонке')],
              ),
      ),
      floatingActionButton: FloatingActionButton.extended(
        onPressed: () => setState(() => _isRow = !_isRow),
        icon: const Icon(Icons.swap_vert),
        label: Text(_isRow ? 'В колонку' : 'В строку'),
      ),
    );
  }
}

class TapCounter extends StatefulWidget {
  const TapCounter({super.key});

  @override
  State<TapCounter> createState() => _TapCounterState();
}

class _TapCounterState extends State<TapCounter> {
  int _taps = 0;

  @override
  Widget build(BuildContext context) {
    return InkWell(
      onTap: () => setState(() => _taps++),
      borderRadius: BorderRadius.circular(12),
      child: Container(
        padding: const EdgeInsets.all(24),
        decoration: BoxDecoration(
          color: Theme.of(context).colorScheme.primaryContainer,
          borderRadius: BorderRadius.circular(12),
        ),
        child: Text(
          'Нажатий: $_taps',
          style: Theme.of(context).textTheme.titleLarge,
        ),
      ),
    );
  }
}
```
4. **Снятие скриншота виджета:** Оберните виджет в `RepaintBoundary` с `GlobalKey` и извлеките массив пикселей в изображение.

<img width="329" height="718" alt="image" src="https://github.com/user-attachments/assets/65c769ea-5c50-4553-b749-ef580bbf9c52" />

```dart
// lib/main_screenshot.dart
import 'dart:typed_data';
import 'dart:ui' as ui;

import 'package:flutter/material.dart';
import 'package:flutter/rendering.dart'; // <-- отсюда берётся RenderRepaintBoundary

void main() => runApp(const ScreenshotApp());

class ScreenshotApp extends StatelessWidget {
  const ScreenshotApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: ScreenshotPage(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class ScreenshotPage extends StatefulWidget {
  const ScreenshotPage({super.key});

  @override
  State<ScreenshotPage> createState() => _ScreenshotPageState();
}

class _ScreenshotPageState extends State<ScreenshotPage> {
  final _boundaryKey = GlobalKey();
  Uint8List? _pngBytes;

  Future<void> _capture() async {
    final boundary =
        _boundaryKey.currentContext?.findRenderObject() as RenderRepaintBoundary?;
    if (boundary == null) return;

    final image = await boundary.toImage(pixelRatio: 2.0);
    final byteData = await image.toByteData(format: ui.ImageByteFormat.png);
    if (byteData == null) return;

    setState(() => _pngBytes = byteData.buffer.asUint8List());
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Скриншот виджета')),
      body: ListView(
        padding: const EdgeInsets.all(16),
        children: [
          RepaintBoundary(
            key: _boundaryKey,
            child: Container(
              padding: const EdgeInsets.all(24),
              decoration: BoxDecoration(
                gradient: const LinearGradient(
                  colors: [Color(0xFF2196F3), Color(0xFF009688)],
                ),
                borderRadius: BorderRadius.circular(16),
              ),
              child: const Column(
                children: [
                  Icon(Icons.flight_takeoff, color: Colors.white, size: 48),
                  SizedBox(height: 12),
                  Text(
                    'Билет в Тбилиси',
                    style: TextStyle(
                        color: Colors.white,
                        fontSize: 24,
                        fontWeight: FontWeight.bold),
                  ),
                  SizedBox(height: 4),
                  Text('Ряд 12, место 4 · 12:40',
                      style: TextStyle(color: Colors.white70)),
                ],
              ),
            ),
          ),
          const SizedBox(height: 16),
          Center(
            child: FilledButton.icon(
              onPressed: _capture,
              icon: const Icon(Icons.camera_alt),
              label: const Text('Сделать скриншот'),
            ),
          ),
          if (_pngBytes != null) ...[
            const SizedBox(height: 16),
            const Text('Снимок (массив пикселей → PNG):'),
            const SizedBox(height: 8),
            Container(
              decoration: BoxDecoration(
                border: Border.all(color: Colors.grey),
                borderRadius: BorderRadius.circular(8),
              ),
              child: Image.memory(_pngBytes!),
            ),
            const SizedBox(height: 8),
            Text('${_pngBytes!.length} байт PNG-данных'),
          ],
        ],
      ),
    );
  }
}
```
5. **Эксперимент с дублированием GlobalKey:** Создайте два виджета с одним и тем же экземпляром `GlobalKey` и изучите ошибку `Duplicate GlobalKey detected in widget tree`.



```dart
// lib/main_duplicate_key.dart
import 'package:flutter/material.dart';

void main() => runApp(const DuplicateKeyApp());

class DuplicateKeyApp extends StatelessWidget {
  const DuplicateKeyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: DuplicateKeyPage(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class DuplicateKeyPage extends StatefulWidget {
  const DuplicateKeyPage({super.key});

  @override
  State<DuplicateKeyPage> createState() => _DuplicateKeyPageState();
}

class _DuplicateKeyPageState extends State<DuplicateKeyPage> {
  // Один экземпляр GlobalKey для ДВУХ виджетов — так делать нельзя,
  // но именно это нам и нужно воспроизвести
  final _sharedKey = GlobalKey();
  bool _duplicate = false;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Duplicate GlobalKey')),
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            const Text(
              'Включите переключатель — оба виджета получат '
              'один и тот же GlobalKey. В консоли появится ошибка:\n'
              'Duplicate GlobalKey detected in widget tree.',
              textAlign: TextAlign.center,
            ),
            const SizedBox(height: 16),
            SwitchListTile(
              title: const Text('Дублировать ключ'),
              value: _duplicate,
              onChanged: (v) => setState(() => _duplicate = v),
            ),
            const SizedBox(height: 24),
            KeyedBox(key: _sharedKey, label: 'Виджет A'),
            const SizedBox(height: 16),
            // Второй виджет с тем же ключом => нарушение контракта GlobalKey
            KeyedBox(
              key: _duplicate ? _sharedKey : UniqueKey(),
              label: 'Виджет B',
            ),
          ],
        ),
      ),
    );
  }
}

class KeyedBox extends StatefulWidget {
  final String label;

  const KeyedBox({super.key, required this.label});

  @override
  State<KeyedBox> createState() => _KeyedBoxState();
}

class _KeyedBoxState extends State<KeyedBox> {
  @override
  void initState() {
    super.initState();
    debugPrint('initState: ${widget.label}');
  }

  @override
  void dispose() {
    debugPrint('dispose: ${widget.label}');
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: const EdgeInsets.all(24),
      color: Colors.amber.shade200,
      child: Text(widget.label, style: Theme.of(context).textTheme.titleLarge),
    );
  }
}
```

---

## Тема 4. Специализированные ключи: PageStorageKey и KeyedSubtree

### PageStorageKey: автоматическое сохранение скролла

Когда пользователь переключает вкладки в `BottomNavigationBar` или `TabBar`, неактивный экран полностью уничтожается из дерева. При возврате назад список обычно сбрасывается в самое начало (`offset = 0.0`), раздражая пользователя.

`PageStorageKey` привязывает позицию скролла к глобальному хранилищу `PageStorage`:

```dart
class TabCatalogView extends StatelessWidget {
  const TabCatalogView({super.key});

  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      // ПОЗИЦИЯ СКРОЛЛА СОХРАНИТСЯ при переключении между вкладками!
      key: const PageStorageKey<String>('catalog_scroll_position'),
      itemCount: 100,
      itemBuilder: (context, index) => ListTile(title: Text('Товар #$index')),
    );
  }
}
```

### KeyedSubtree: добавление ключа чужому виджету

Используется, когда необходимо обернуть виджет сторонней библиотеки, конструктор которого не принимает параметр `key`:

```dart
Widget wrapThirdPartyWidget(Widget externalWidget, String id) {
  return KeyedSubtree(
    key: ValueKey(id),
    child: externalWidget,
  );
}
```

### Задания для закрепления

1. **Сохранение скролла в двух табах:** Создайте экран с двумя вкладками `TabBarView`, добавьте в каждую длинный список с `PageStorageKey` и проверьте сохранение позиции при переключении.



```dart
import 'package:flutter/material.dart';

void main() => runApp(const TabScrollApp());

class TabScrollApp extends StatelessWidget {
  const TabScrollApp({super.key});

  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: TwoTabsPage(),
    debugShowCheckedModeBanner: false,
  );
}

class TwoTabsPage extends StatefulWidget {
  const TwoTabsPage({super.key});

  @override
  State<TwoTabsPage> createState() => _TwoTabsPageState();
}

class _TwoTabsPageState extends State<TwoTabsPage> with SingleTickerProviderStateMixin {
  late final TabController _tabController;

  // Уникальные ключи для каждого таба — так Flutter запомнит позицию скролла
  final _keyTab1 = PageStorageKey('tab_1');
  final _keyTab2 = PageStorageKey('tab_2');

  @override
  void initState() {
    super.initState();
    _tabController = TabController(length: 2, vsync: this);
  }

  @override
  void dispose() {
    _tabController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Два таба + PageStorageKey'),
        bottom: TabBar(
          controller: _tabController,
          tabs: const [
            Tab(text: 'Таб 1'),
            Tab(text: 'Таб 2'),
          ],
        ),
      ),
      body: TabBarView(
        controller: _tabController,
        children: [
          // Таб 1: длинный список с ключом
          ListView.builder(
            key: _keyTab1,
            itemCount: 100,
            itemBuilder: (context, index) => ListTile(
              title: Text('Элемент \$index в Табе 1'),
            ),
          ),
          // Таб 2: длинный список с другим ключом
          ListView.builder(
            key: _keyTab2,
            itemCount: 100,
            itemBuilder: (context, index) => ListTile(
              title: Text('Элемент \$index в Табе 2'),
            ),
          ),
        ],
      ),
    );
  }
}
```
2. **Изоляция вложенного скролла:** Сделайте горизонтальную карусель внутри вертикального списка, сохранив позицию горизонтального свайпа через `PageStorageKey`.

<img width="329" height="714" alt="image" src="https://github.com/user-attachments/assets/0df77bbe-326f-403b-baa9-1a7d08d63c0f" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const NestedScrollApp());

class NestedScrollApp extends StatelessWidget {
  const NestedScrollApp({super.key});

  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: NestedScrollPage(),
    debugShowCheckedModeBanner: false,
  );
}

class NestedScrollPage extends StatelessWidget {
  const NestedScrollPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Вложенный скролл')),
      body: ListView.builder(
        padding: const EdgeInsets.all(12),
        itemCount: 10,
        itemBuilder: (context, index) {
          if (index == 3) {
            return Card(
              margin: const EdgeInsets.symmetric(vertical: 8),
              child: Padding(
                padding: const EdgeInsets.all(8),
                child: HorizontalCarousel(),
              ),
            );
          }
          return ListTile(title: Text('Строка \$index (обычный элемент)'));
        },
      ),
    );
  }
}

class HorizontalCarousel extends StatefulWidget {
  const HorizontalCarousel({super.key});

  @override
  State<HorizontalCarousel> createState() => _HorizontalCarouselState();
}

class _HorizontalCarouselState extends State<HorizontalCarousel> {
  // Уникальный ключ для сохранения позиции горизонтального скролла
  final _key = PageStorageKey('horizontal_carousel');

  @override
  Widget build(BuildContext context) {
    return SizedBox(
      height: 120,
      child: ListView.builder(
        key: _key, // ключевой момент: ключ на самом ListView
        scrollDirection: Axis.horizontal,
        itemCount: 20,
        itemBuilder: (context, i) => Padding(
          padding: const EdgeInsets.symmetric(horizontal: 8),
          child: Container(
            width: 100,
            decoration: BoxDecoration(
              color: i % 2 == 0 ? Colors.blue : Colors.green,
              borderRadius: BorderRadius.circular(8),
            ),
            child: Center(
              child: Text('Карточка \$i', style: const TextStyle(color: Colors.white)),
            ),
          ),
        ),
      ),
    );
  }
}
```
3. **Оборачивание через KeyedSubtree:** Оберните готовый виджет стороннего графика в `KeyedSubtree` для безопасного перемещения в списке.

<img width="328" height="717" alt="image" src="https://github.com/user-attachments/assets/783b07da-1356-4be2-9d36-6472b1665634" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const KeyedSubtreeApp());

class KeyedSubtreeApp extends StatelessWidget {
  const KeyedSubtreeApp({super.key});

  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: MoveableCardPage(),
    debugShowCheckedModeBanner: false,
  );
}

class MoveableCardPage extends StatefulWidget {
  const MoveableCardPage({super.key});

  @override
  State<MoveableCardPage> createState() => _MoveableCardPageState();
}

class _MoveableCardPageState extends State<MoveableCardPage> {
  bool _cardInFirstList = true;
  // Один и тот же GlobalKey для одного и того же виджета — это и есть «сохранение состояния»
  final _cardKey = GlobalKey<MoveableCardState>();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Перемещение с сохранением состояния'),
      ),
      body: Column(
        children: [
          Expanded(
            child: _cardInFirstList
                ? _buildList('Список 1', [MoveableCard(key: _cardKey)])
                : _buildList('Список 2', [MoveableCard(key: _cardKey)]),
          ),
          Padding(
            padding: const EdgeInsets.all(16.0),
            child: ElevatedButton(
              onPressed: () => setState(() => _cardInFirstList = !_cardInFirstList),
              child: Text(_cardInFirstList ? 'Переместить в Список 2' : 'Переместить в Список 1'),
            ),
          ),
        ],
      ),
    );
  }

  Widget _buildList(String title, List<Widget> children) {
    return ListView(
      padding: const EdgeInsets.all(8.0),
      children: [
        ListTile(
          title: Text(title, style: const TextStyle(fontWeight: FontWeight.bold, fontSize: 18)),
          contentPadding: const EdgeInsets.only(bottom: 12.0),
        ),
        ...children,
        // Добавим несколько обычных элементов, чтобы было видно, что список длинный
        for (int i = 0; i < 10; i++)
          ListTile(
            title: Text('Обычный элемент \$i'),
            tileColor: Colors.grey,
          ),
      ],
    );
  }
}

// Сам виджет, состояние которого мы хотим сохранить
class MoveableCard extends StatefulWidget {
  const MoveableCard({super.key});

  @override
  State<MoveableCard> createState() => MoveableCardState();
}

class MoveableCardState extends State<MoveableCard> {
  int _counter = 0;

  @override
  Widget build(BuildContext context) {
    return Card(
      margin: const EdgeInsets.only(bottom: 16.0),
      elevation: 4,
      child: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            const Text('«График» (счётчик состояния)'),
            const SizedBox(height: 8),
            Text('Значение: \$_counter', style: const TextStyle(fontSize: 20, fontWeight: FontWeight.bold)),
            const SizedBox(height: 16),
            ElevatedButton.icon(
              onPressed: () => setState(() => _counter++),
              icon: const Icon(Icons.add),
              label: const Text('+1'),
            ),
          ],
        ),
      ),
    );
  }
}
```
4. **Программное чтение из PageStorage:** Считайте сохраненное значение смещения скролла напрямую через `PageStorage.of(context).readState(context, ...)`.

<img width="331" height="717" alt="image" src="https://github.com/user-attachments/assets/b43d21bb-2900-4536-af01-2d0b88b0654e" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const Task4App());

class Task4App extends StatelessWidget {
  const Task4App({super.key});

  @override
  Widget build(BuildContext context) => const MaterialApp(home: Task4Page());
}

class Task4Page extends StatefulWidget {
  const Task4Page({super.key});

  @override
  State<Task4Page> createState() => _Task4PageState();
}

class _Task4PageState extends State<Task4Page> {
  final _bucket = PageStorageBucket();
  final _key = PageStorageKey('task4_key');
  String _text = 'ничего не записано';

  void _write() {
    _bucket.writeState(context, 'Привет из PageStorage!', identifier: _key);
    ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text('Записано')));
  }

  Future<void> _read() async {
    final v = await _bucket.readState(context, identifier: _key);
    setState(() => _text = v ?? 'пусто');
    ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text('Прочитано: $_text')));
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Задача 4: PageStorage')),
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            // Обязательно: PageStorage связывает bucket и ключи
            PageStorage(bucket: _bucket, child: const SizedBox.shrink()),
            const Text('Статус:'),
            const SizedBox(height: 8),
            Text('$_text', style: const TextStyle(fontSize: 16)),
            const SizedBox(height: 24),
            Row(
              children: [
                ElevatedButton(onPressed: _write, child: const Text('Записать')),
                const SizedBox(width: 12),
                ElevatedButton(
                  onPressed: () async => await _read(),
                  child: const Text('Прочитать'),
                ),
              ],
            ),
          ],
        ),
      ),
    );
  }
}
```
5. **Сброс сохраненной позиции:** Реализуйте кнопку «В начало», очищающую сохраненное смещение в `PageStorage`.

<img width="331" height="716" alt="image" src="https://github.com/user-attachments/assets/570f1f56-9eaf-4ed6-8534-d6410bd3d221" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const Task5App());

class Task5App extends StatelessWidget {
  const Task5App({super.key});

  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: Task5Page(),
    debugShowCheckedModeBanner: false,
  );
}

class Task5Page extends StatefulWidget {
  const Task5Page({super.key});

  @override
  State<Task5Page> createState() => _Task5PageState();
}

class _Task5PageState extends State<Task5Page> {
  final _bucket = PageStorageBucket();
  final _key = PageStorageKey<String>('task5_list');

  void _reset() {
    // «Очищаем» запись. В стандартном API нет метода removeState,
    // поэтому записываем null.
    _bucket.writeState(context, null, identifier: _key);
    ScaffoldMessenger.of(context).showSnackBar(
      const SnackBar(content: Text('Позиция сброшена («в начало»)')),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Задача 5: сброс позиции')),
      body: PageStorage(
        bucket: _bucket,
        child: Center(
          child: ListView.builder(
            key: _key, // PageStorageKey для Scrollable
            itemCount: 100,
            itemBuilder: (context, i) => ListTile(title: Text('Элемент $i')),
          ),
        ),
      ),
    );
  }
}
```
---

## 50 Смешанных заданий по работе с ключами

Задания охватывают реальные кейсы промышленной разработки (динамические списки, формы, видеоплееры, сложные анимации, оптимизация кэша).

### Блок 1: Диагностика и устранение багов со стейтом (1–10)

1. **Список чекбоксов покупок:** Исправьте ошибку залипания галочек при удалении выполненных покупок из середины списка через `ValueKey(item.id)`.

<img width="333" height="721" alt="image" src="https://github.com/user-attachments/assets/1d170264-4b9e-4528-9b27-bb2f4e03d8e5" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const ShoppingApp());

class ShoppingApp extends StatelessWidget {
  const ShoppingApp({super.key});

  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: ShoppingScreen(),
    debugShowCheckedModeBanner: false,
  );
}

class ShoppingScreen extends StatefulWidget {
  const ShoppingScreen({super.key});

  @override
  State<ShoppingScreen> createState() => _ShoppingScreenState();
}

class _ShoppingScreenState extends State<ShoppingScreen> {
  final items = [
    Item(id: '1', title: 'Молоко', checked: false),
    Item(id: '2', title: 'Хлеб', checked: false),
    Item(id: '3', title: 'Яйца', checked: false),
    Item(id: '4', title: 'Масло', checked: false),
  ];

  void _toggle(String id) {
    setState(() {
      final index = items.indexWhere((x) => x.id == id);
      if (index != -1) items[index].checked = !items[index].checked;
    });
  }

  void _remove(String id) {
    setState(() => items.removeWhere((x) => x.id == id));
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Список покупок')),
      body: ListView.builder(
        itemCount: items.length,
        itemBuilder: (context, index) {
          final item = items[index];
          return Card(
            key: ValueKey(item.id),
            child: ListTile(
              leading: Checkbox(
                value: item.checked,
                onChanged: (_) => _toggle(item.id),
              ),
              title: Text(item.title),
              trailing: IconButton(
                icon: const Icon(Icons.delete),
                onPressed: () => _remove(item.id),
              ),
            ),
          );
        },
      ),
    );
  }
}

class Item {
  final String id;
  final String title;
  bool checked;

  Item({required this.id, required this.title, this.checked = false});
}
```
2. **Сортируемые таймеры:** Сделайте 3 независимых секундомера в колонке, добавьте кнопку сортировки по времени и сохраните привязку таймеров к своим карточкам.

<img width="326" height="711" alt="image" src="https://github.com/user-attachments/assets/3b7865a4-2473-41e9-9bc5-c7713b295b33" />

```dart
import 'dart:async';

import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: Screen(),
    debugShowCheckedModeBanner: false,
  );
}

class Screen extends StatefulWidget {
  const Screen({super.key});

  @override
  State<Screen> createState() => _ScreenState();
}

class _ScreenState extends State<Screen> {
  final items = [
    StopwatchItem(id: '1', title: 'Секундомер 1'),
    StopwatchItem(id: '2', title: 'Секундомер 2'),
    StopwatchItem(id: '3', title: 'Секундомер 3'),
  ];

  Timer? _updateTimer;

  void _ensureUpdateTimer() {
    if (_updateTimer != null) return;
    _updateTimer = Timer.periodic(const Duration(seconds: 1), (_) {
      setState(() {
        for (final item in items) {
          if (item.isRunning) item.seconds++;
        }
      });
    });
  }

  void _stopTimerIfIdle() {
    if (!items.any((i) => i.isRunning)) {
      _updateTimer?.cancel();
      _updateTimer = null;
    }
  }

  void _start(String id) {
    setState(() {
      items.firstWhere((i) => i.id == id).isRunning = true;
    });
    _ensureUpdateTimer();
  }

  void _stop(String id) {
    setState(() {
      items.firstWhere((i) => i.id == id).isRunning = false;
    });
    _stopTimerIfIdle();
  }

  void _sort() {
    setState(() => items.sort((a, b) => b.seconds.compareTo(a.seconds)));
  }

  @override
  void dispose() {
    _updateTimer?.cancel();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Сортируемые таймеры'),
        actions: [
          Padding(
            padding: const EdgeInsets.only(right: 8),
            child: TextButton(
              onPressed: _sort,
              child: const Text('Сортировать'),
            ),
          ),
        ],
      ),
      body: ListView(
        padding: const EdgeInsets.all(8),
        children: items
            .map((item) => Card(
                  key: ValueKey(item.id),
                  child: Padding(
                    padding: const EdgeInsets.all(12),
                    child: Row(
                      children: [
                        Expanded(
                          child: Column(
                            crossAxisAlignment: CrossAxisAlignment.start,
                            children: [
                              Text(item.title),
                              const SizedBox(height: 4),
                              Text(
                                '${item.seconds} сек',
                                style: const TextStyle(
                                    fontSize: 20, fontWeight: FontWeight.bold),
                              ),
                              Text(item.isRunning ? 'Идёт' : 'Остановлен'),
                            ],
                          ),
                        ),
                        ElevatedButton(
                          onPressed: () => _start(item.id),
                          child: const Text('Старт'),
                        ),
                        const SizedBox(width: 8),
                        ElevatedButton(
                          onPressed: () => _stop(item.id),
                          child: const Text('Стоп'),
                        ),
                      ],
                    ),
                  ),
                ))
            .toList(),
      ),
    );
  }
}

class StopwatchItem {
  final String id;
  final String title;
  int seconds;
  bool isRunning;

  StopwatchItem({required this.id, required this.title})
      : seconds = 0,
        isRunning = false;
}
```
3. **Поля ввода с масками телефонов:** Устраните перенос введенного текста на соседние поля при динамическом удалении строк из формы контактов.

<img width="331" height="718" alt="image" src="https://github.com/user-attachments/assets/dcacff53-b43b-4390-8a8b-376ab6360f0c" />

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: ContactsScreen(),
    debugShowCheckedModeBanner: false,
  );
}

class ContactsScreen extends StatefulWidget {
  const ContactsScreen({super.key});

  @override
  State<ContactsScreen> createState() => _ContactsScreenState();
}

class _ContactsScreenState extends State<ContactsScreen> {
  final rows = <ContactRow>[
    ContactRow(name: 'Иван'),
    ContactRow(name: 'Мария'),
    ContactRow(name: 'Пётр'),
  ];

  void _removeRow(ContactRow row) {
    setState(() {
      row.controller.dispose(); // освобождаем контроллер удалённой строки
      rows.remove(row);
    });
  }

  void _addRow() {
    setState(() => rows.add(ContactRow(name: 'Новый контакт')));
  }

  @override
  void dispose() {
    for (final r in rows) {
      r.controller.dispose();
    }
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Контакты'),
        actions: [
          IconButton(onPressed: _addRow, icon: const Icon(Icons.add)),
        ],
      ),
      body: ListView.builder(
        itemCount: rows.length,
        itemBuilder: (context, index) {
          final row = rows[index];
          return Card(
            key: ValueKey(row.id), // ← стабильный ключ по ID строки
            child: ListTile(
              title: Text(row.name),
              subtitle: TextField(
                controller: row.controller, // ← свой контроллер у каждой строки
                keyboardType: TextInputType.phone,
                inputFormatters: [_PhoneMaskFormatter()],
                decoration: const InputDecoration(
                  hintText: '+7 (___) ___-__-__',
                ),
              ),
              trailing: IconButton(
                icon: const Icon(Icons.delete),
                onPressed: () => _removeRow(row),
              ),
            ),
          );
        },
      ),
    );
  }
}

class ContactRow {
  final String id = DateTime.now().microsecondsSinceEpoch.toString();
  final String name;
  final controller = TextEditingController();

  ContactRow({required this.name});
}

/// Маска телефона: +7 (999) 999-99-99
class _PhoneMaskFormatter extends TextInputFormatter {
  @override
  TextEditingValue formatEditUpdate(
    TextEditingValue oldValue,
    TextEditingValue newValue,
  ) {
    final digits = newValue.text.replaceAll(RegExp(r'\D'), '');
    final limited = digits.length > 11 ? digits.substring(0, 11) : digits;
    final buffer = StringBuffer();

    if (limited.isNotEmpty) buffer.write('+7');
    for (var i = 1; i < limited.length; i++) {
      final pos = i; // 0 — уже занято кодом страны
      if (pos == 1) buffer.write(' (');
      if (pos == 4) buffer.write(') ');
      if (pos == 7) buffer.write('-');
      if (pos == 9) buffer.write('-');
      buffer.write(limited[i]);
    }

    final text = buffer.toString();
    return TextEditingValue(
      text: text,
      selection: TextSelection.collapsed(offset: text.length),
    );
  }
}
```
4. **Рейтинг карточек со звездами:** Сделайте список товаров со звездочным рейтингом внутри `StatefulWidget`, исключив сдвиг звезд при фильтрации каталога.

<img width="331" height="717" alt="image" src="https://github.com/user-attachments/assets/8422a227-71da-481f-9e2e-448dcae3a1d7" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: CatalogScreen(),
    debugShowCheckedModeBanner: false,
  );
}

class CatalogScreen extends StatefulWidget {
  const CatalogScreen({super.key});

  @override
  State<CatalogScreen> createState() => _CatalogScreenState();
}

class _CatalogScreenState extends State<CatalogScreen> {
  // Категория фильтра: null — показываем всё
  String? _categoryFilter;

  final products = [
    Product(id: '1', title: 'Ноутбук', price: 79999, category: 'Электроника', rating: 4),
    Product(id: '2', title: 'Кроссовки', price: 5499, category: 'Одежда', rating: 2),
    Product(id: '3', title: 'Смартфон', price: 45999, category: 'Электроника', rating: 5),
    Product(id: '4', title: 'Куртка', price: 8999, category: 'Одежда', rating: 1),
    Product(id: '5', title: 'Наушники', price: 12999, category: 'Электроника', rating: 3),
  ];

  List<Product> get _visibleProducts {
    if (_categoryFilter == null) return products;
    return products.where((p) => p.category == _categoryFilter).toList();
  }

  void _setRating(Product product, int newRating) {
    setState(() => product.rating = newRating);
  }

  @override
  Widget build(BuildContext context) {
    final visible = _visibleProducts;

    return Scaffold(
      appBar: AppBar(title: const Text('Каталог')),
      body: Column(
        children: [
          // Фильтр по категориям
          Padding(
            padding: const EdgeInsets.symmetric(horizontal: 8, vertical: 4),
            child: Wrap(
              spacing: 8,
              children: [
                ChoiceChip(
                  label: const Text('Все'),
                  selected: _categoryFilter == null,
                  onSelected: (_) => setState(() => _categoryFilter = null),
                ),
                ChoiceChip(
                  label: const Text('Электроника'),
                  selected: _categoryFilter == 'Электроника',
                  onSelected: (_) => setState(() => _categoryFilter = 'Электроника'),
                ),
                ChoiceChip(
                  label: const Text('Одежда'),
                  selected: _categoryFilter == 'Одежда',
                  onSelected: (_) => setState(() => _categoryFilter = 'Одежда'),
                ),
              ],
            ),
          ),
          Expanded(
            child: visible.isEmpty
                ? const Center(child: Text('Ничего не найдено'))
                : ListView.builder(
                    itemCount: visible.length,
                    itemBuilder: (context, index) {
                      final product = visible[index];
                      return ProductCard(
                        key: ValueKey(product.id), // ← стабильный ключ
                        product: product,
                        onRated: (r) => _setRating(product, r),
                      );
                    },
                  ),
          ),
        ],
      ),
    );
  }
}

class Product {
  final String id;
  final String title;
  final int price;
  final String category;
  int rating; // ← рейтинг живёт здесь, в данных

  Product({
    required this.id,
    required this.title,
    required this.price,
    required this.category,
    required this.rating,
  });
}

/// Карточка товара со звёздами. StatefulWidget — по условию задачи,
/// но своё локальное состояние не хранит: читает product.rating.
class ProductCard extends StatefulWidget {
  final Product product;
  final ValueChanged<int> onRated;

  const ProductCard({
    super.key,
    required this.product,
    required this.onRated,
  });

  @override
  State<ProductCard> createState() => _ProductCardState();
}

class _ProductCardState extends State<ProductCard> {
  @override
  Widget build(BuildContext context) {
    final product = widget.product;

    return Card(
      child: Padding(
        padding: const EdgeInsets.all(12),
        child: Row(
          children: [
            Expanded(
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(
                    product.title,
                    style: const TextStyle(fontSize: 16, fontWeight: FontWeight.bold),
                  ),
                  Text('${product.category} · ${product.price} ₽'),
                ],
              ),
            ),
            // 5 звёзд: закрашены те, чей номер <= рейтинга
            Row(
              children: List.generate(5, (i) {
                final starIndex = i + 1;
                return IconButton(
                  padding: EdgeInsets.zero,
                  constraints: const BoxConstraints(),
                  icon: Icon(
                    starIndex <= product.rating ? Icons.star : Icons.star_border,
                    color: Colors.amber,
                  ),
                  onPressed: () => widget.onRated(starIndex),
                );
              }),
            ),
          ],
        ),
      ),
    );
  }
}
```
5. **Список раскрывающихся аккордеонов:** Обеспечьте сохранение состояния «Раскрыт/Свернут» за конкретной статьей базы знаний при поиске.

<img width="331" height="719" alt="image" src="https://github.com/user-attachments/assets/b3acc82d-ed8b-4a49-8a5c-b56a0876aaa2" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: FaqScreen(),
    debugShowCheckedModeBanner: false,
  );
}

class FaqScreen extends StatefulWidget {
  const FaqScreen({super.key});

  @override
  State<FaqScreen> createState() => _FaqScreenState();
}

class _FaqScreenState extends State<FaqScreen> {
  String _query = '';

  final articles = [
    Article(
      id: '1',
      title: 'Как сбросить пароль',
      body: 'Зайдите в настройки профиля, выберите «Безопасность» и нажмите «Сбросить пароль». На почту придёт ссылка для восстановления.',
    ),
    Article(
      id: '2',
      title: 'Как изменить почту',
      body: 'Откройте профиль, раздел «Контакты», введите новый адрес и подтвердите его по письму.',
    ),
    Article(
      id: '3',
      title: 'Как удалить аккаунт',
      body: 'В настройках профиля выберите «Удалить аккаунт». Восстановление возможно в течение 30 дней.',
    ),
    Article(
      id: '4',
      title: 'Как оформить возврат',
      body: 'Откройте заказ в личном кабинете и нажмите «Вернуть товар». Срок возврата — 14 дней.',
    ),
  ];

  List<Article> get _visibleArticles {
    if (_query.isEmpty) return articles;
    return articles
        .where((a) =>
            a.title.toLowerCase().contains(_query.toLowerCase()) ||
            a.body.toLowerCase().contains(_query.toLowerCase()))
        .toList();
  }

  @override
  Widget build(BuildContext context) {
    final visible = _visibleArticles;

    return Scaffold(
      appBar: AppBar(title: const Text('База знаний')),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(8),
            child: TextField(
              decoration: const InputDecoration(
                hintText: 'Поиск по статьям',
                prefixIcon: Icon(Icons.search),
                border: OutlineInputBorder(),
              ),
              onChanged: (value) => setState(() => _query = value),
            ),
          ),
          Expanded(
            child: visible.isEmpty
                ? const Center(child: Text('Ничего не найдено'))
                : ListView.builder(
                    itemCount: visible.length,
                    itemBuilder: (context, index) {
                      final article = visible[index];
                      return ExpansionTile(
                        key: ValueKey(article.id), // ← привязка плитки к статье
                        title: Text(article.title),
                        initiallyExpanded: article.isExpanded, // читаем из модели
                        onExpansionChanged: (expanded) =>
                            setState(() => article.isExpanded = expanded),
                        children: [
                          Padding(
                            padding: const EdgeInsets.fromLTRB(16, 0, 16, 16),
                            child: Align(
                              alignment: Alignment.centerLeft,
                              child: Text(article.body),
                            ),
                          ),
                        ],
                      );
                    },
                  ),
          ),
        ],
      ),
    );
  }
}

class Article {
  final String id;
  final String title;
  final String body;
  bool isExpanded; // ← состояние «Раскрыт/Свернут» живёт в данных

  Article({
    required this.id,
    required this.title,
    required this.body,
    this.isExpanded = false,
  });
}
```
6. **Цветные карточки с анимацией:** Сверстайте список из 4 анимированных цветных блоков, продемонстрировав корректный обмен позициями через `ValueKey`.

<img width="330" height="718" alt="image" src="https://github.com/user-attachments/assets/a882c4b3-f8b9-4d8c-9fdf-ae646219656f" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: Screen(),
    debugShowCheckedModeBanner: false,
  );
}

class Screen extends StatefulWidget {
  const Screen({super.key});

  @override
  State<Screen> createState() => _ScreenState();
}

class _ScreenState extends State<Screen> {
  final items = [
    CardItem(id: 'c1', color: Colors.red, title: 'Красная'),
    CardItem(id: 'c2', color: Colors.green, title: 'Зелёная'),
    CardItem(id: 'c3', color: Colors.blue, title: 'Синяя'),
    CardItem(id: 'c4', color: Colors.orange, title: 'Оранжевая'),
  ];

  bool _expanded = false;

  void _swap(int i, int j) {
    setState(() {
      final tmp = items[i];
      items[i] = items[j];
      items[j] = tmp;
    });
  }

  void _toggleAnimation() {
    setState(() => _expanded = !_expanded);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Цветные карточки'),
        actions: [
          TextButton(
            onPressed: _toggleAnimation,
            child: const Text('Анимация'),
          ),
        ],
      ),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(12),
            child: Row(
              mainAxisAlignment: MainAxisAlignment.spaceAround,
              children: [
                ElevatedButton(onPressed: () => _swap(0, 2), child: const Text('↔ 1 и 3')),
                ElevatedButton(onPressed: () => _swap(1, 3), child: const Text('↔ 2 и 4')),
              ],
            ),
          ),
          Expanded(
            child: ReorderableListView(
              children: items.map((item) {
                final isSelected = item.id == 'c1';
                return Card(
                  key: ValueKey(item.id), // ← привязка карточки к объекту
                  margin: const EdgeInsets.symmetric(horizontal: 12, vertical: 6),
                  child: AnimatedContainer(
                    duration: const Duration(milliseconds: 300),
                    curve: Curves.easeInOut,
                    decoration: BoxDecoration(
                      color: item.color,
                      borderRadius: BorderRadius.circular(12),
                    ),
                    padding: EdgeInsets.all(_expanded && isSelected ? 32 : 16),
                    child: Text(
                      '${item.title} (ID: ${item.id})',
                      style: const TextStyle(color: Colors.white, fontSize: 16),
                    ),
                  ),
                );
              }).toList(),
              onReorder: (oldIndex, newIndex) {
                setState(() {
                  // В Flutter newIndex считается после удаления, поэтому корректируем
                  if (oldIndex < newIndex) newIndex -= 1;
                  final item = items.removeAt(oldIndex);
                  items.insert(newIndex, item);
                });
              },
            ),
          ),
        ],
      ),
    );
  }
}

class CardItem {
  final String id;
  final Color color;
  final String title;

  CardItem({required this.id, required this.color, required this.title});
}
```
7. **Индикатор ввода символов:** Устраните баг сброса счетчика оставшихся символов при динамическом добавлении нового поля ввода в форму.

<img width="331" height="718" alt="image" src="https://github.com/user-attachments/assets/d2cd9f71-5afa-447f-833c-20477e9bc21b" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: FeedbackScreen(),
    debugShowCheckedModeBanner: false,
  );
}

class FeedbackScreen extends StatefulWidget {
  const FeedbackScreen({super.key});

  @override
  State<FeedbackScreen> createState() => _FeedbackScreenState();
}

class _FeedbackScreenState extends State<FeedbackScreen> {
  final fields = <InputField>[
    InputField(label: 'Первое поле'),
    InputField(label: 'Второе поле'),
  ];

  void _addField() {
    setState(() => fields.add(InputField(label: 'Поле ${fields.length + 1}')));
  }

  // Добавляем новую строку в НАЧАЛО списка — самый жёсткий тест на «переезд» состояния
  void _addFieldAtTop() {
    setState(() => fields.insert(0, InputField(label: 'Поле сверху')));
  }

  @override
  void dispose() {
    for (final f in fields) {
      f.controller.dispose();
    }
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Форма обратной связи'),
        actions: [
          IconButton(
            icon: const Icon(Icons.playlist_add),
            tooltip: 'Поле сверху',
            onPressed: _addFieldAtTop,
          ),
          IconButton(
            icon: const Icon(Icons.add),
            tooltip: 'Поле в конец',
            onPressed: _addField,
          ),
        ],
      ),
      body: ListView.builder(
        padding: const EdgeInsets.all(12),
        itemCount: fields.length,
        itemBuilder: (context, index) {
          final field = fields[index];
          return Padding(
            key: ValueKey(field.id), // ← привязка поля ввода к объекту
            padding: const EdgeInsets.only(bottom: 16),
            child: TextField(
              controller: field.controller, // ← свой контроллер у каждой строки
              maxLength: field.maxLength,
              decoration: InputDecoration(
                labelText: field.label,
                border: const OutlineInputBorder(),
                // Счётчик не хранится нигде: он каждый раз вычисляется из текста
                counterText:
                    'Осталось: ${field.maxLength - field.controller.text.length}',
              ),
            ),
          );
        },
      ),
    );
  }
}

class InputField {
  static int _counter = 0;

  final String id;
  final String label;
  final int maxLength;
  final TextEditingController controller;

  InputField({required this.label})
      : id = 'field_${_counter++}',
        maxLength = 50,
        controller = TextEditingController();
}
```
8. **Радио-группа с кастомным выбором:** Исправьте сброс выбранного способа доставки при смене адреса в корзине.

<img width="330" height="717" alt="image" src="https://github.com/user-attachments/assets/75ce98f3-38cd-4d33-adf3-51bf18261a63" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: CartScreen(),
    debugShowCheckedModeBanner: false,
  );
}

class CartScreen extends StatefulWidget {
  const CartScreen({super.key});

  @override
  State<CartScreen> createState() => _CartScreenState();
}

class _CartScreenState extends State<CartScreen> {
  final addresses = ['Москва, ул. Ленина, 1', 'Тула, пр. Мира, 25', 'Новомосковск, ул. Комсомольская, 8'];
  String _address = 'Москва, ул. Ленина, 1';

  // Единственный источник правды: выбранный способ живёт в состоянии корзины,
  // а не в состоянии радио-плиток
  String? _deliveryId;

  final deliveries = [
    Delivery(id: 'courier', title: 'Курьером', price: 299),
    Delivery(id: 'pickup', title: 'Самовывоз', price: 0),
    Delivery(id: 'post', title: 'Почта России', price: 199),
  ];

  void _changeAddress(String? value) {
    setState(() {
      _address = value ?? _address;
      // ВАЖНО: здесь мы НЕ трогаем _deliveryId —
      // поэтому смена адреса не сбрасывает выбранный способ
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Корзина')),
      body: ListView(
        padding: const EdgeInsets.all(12),
        children: [
          // Блок адреса
          DropdownButtonFormField<String>(
            value: _address,
            decoration: const InputDecoration(
              labelText: 'Адрес доставки',
              border: OutlineInputBorder(),
            ),
            items: addresses
                .map((a) => DropdownMenuItem(value: a, child: Text(a)))
                .toList(),
            onChanged: _changeAddress,
          ),
          const SizedBox(height: 16),
          const Text('Способ доставки',
              style: TextStyle(fontSize: 16, fontWeight: FontWeight.bold)),
          // Радио-группа: каждый элемент — по id доставки
          ...deliveries.map((d) => RadioGroupTile(
                key: ValueKey(d.id), // ← стабильный ключ, не зависит от адреса
                delivery: d,
                groupValue: _deliveryId, // читаем из модели
                onChanged: (id) => setState(() => _deliveryId = id),
              )),
          const SizedBox(height: 16),
          // Итог (пересчитывается на каждом билде из модели)
          if (_deliveryId != null)
            Builder(builder: (context) {
              final d = deliveries.firstWhere((x) => x.id == _deliveryId);
              return Text(
                'Итого: ${d.price} ₽ · $_address',
                style: const TextStyle(fontSize: 16),
              );
            }),
        ],
      ),
    );
  }
}

class Delivery {
  final String id;
  final String title;
  final int price;

  Delivery({required this.id, required this.title, required this.price});
}

/// Плитка радио-кнопки. Своего состояния не хранит:
/// «выбрано ли» спрашивает у groupValue, который пришёл сверху.
class RadioGroupTile extends StatelessWidget {
  final Delivery delivery;
  final String? groupValue;
  final ValueChanged<String?> onChanged;

  const RadioGroupTile({
    super.key,
    required this.delivery,
    required this.groupValue,
    required this.onChanged,
  });

  @override
  Widget build(BuildContext context) {
    return RadioListTile<String>(
      title: Text(delivery.title),
      subtitle: Text('${delivery.price} ₽'),
      value: delivery.id,
      groupValue: groupValue,
      onChanged: onChanged,
    );
  }
}
```

9. **Плеер аудио-семплов:** Устраните перескакивание прогресс-бара трека на чужую песню при удалении верхнего аудиофайла.

<img width="330" height="717" alt="image" src="https://github.com/user-attachments/assets/8ab79b67-e0eb-452c-b1fc-cf1414d0714e" />

```dart
import 'dart:async';
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: PlayerScreen(),
    debugShowCheckedModeBanner: false,
  );
}

class PlayerScreen extends StatefulWidget {
  const PlayerScreen({super.key});

  @override
  State<PlayerScreen> createState() => _PlayerScreenState();
}

class _PlayerScreenState extends State<PlayerScreen> {
  final tracks = [
    Track(id: 't1', title: 'Летний дождь', durationSec: 180),
    Track(id: 't2', title: 'Городские огни', durationSec: 240),
    Track(id: 't3', title: 'Тихий вечер', durationSec: 150),
    Track(id: 't4', title: 'Утро в горах', durationSec: 200),
  ];

  Timer? _ticker;

  void _ensureTicker() {
    if (_ticker != null) return;
    _ticker = Timer.periodic(const Duration(seconds: 1), (_) {
      setState(() {
        for (final t in tracks) {
          if (t.isPlaying) {
            t.positionSec++;
            if (t.positionSec >= t.durationSec) {
              t.positionSec = t.durationSec;
              t.isPlaying = false;
            }
          }
        }
      });
      _stopTickerIfIdle();
    });
  }

  void _stopTickerIfIdle() {
    if (!tracks.any((t) => t.isPlaying)) {
      _ticker?.cancel();
      _ticker = null;
    }
  }

  void _togglePlay(Track track) {
    setState(() {
      if (track.isPlaying) {
        track.isPlaying = false;
      } else {
        // Пауза остальных — как в обычном плеере
        for (final t in tracks) {
          t.isPlaying = false;
        }
        track.isPlaying = true;
      }
    });
    _ensureTicker();
    _stopTickerIfIdle();
  }

  void _removeTop() {
    if (tracks.isEmpty) return;
    setState(() => tracks.removeAt(0)); // ← удаление верхнего файла
    _stopTickerIfIdle();
  }

  void _removeAt(int index) {
    setState(() => tracks.removeAt(index));
    _stopTickerIfIdle();
  }

  @override
  void dispose() {
    _ticker?.cancel();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Плеер семплов'),
        actions: [
          IconButton(
            icon: const Icon(Icons.delete_sweep),
            tooltip: 'Удалить верхний трек',
            onPressed: _removeTop,
          ),
        ],
      ),
      body: ListView.builder(
        padding: const EdgeInsets.all(12),
        itemCount: tracks.length,
        itemBuilder: (context, index) {
          final track = tracks[index];
          return TrackTile(
            key: ValueKey(track.id), // ← плитка привязана к треку, а не к позиции
            track: track,
            onTogglePlay: () => _togglePlay(track),
            onDelete: () => _removeAt(index),
          );
        },
      ),
    );
  }
}

class TrackTile extends StatelessWidget {
  final Track track;
  final VoidCallback onTogglePlay;
  final VoidCallback onDelete;

  const TrackTile({
    super.key,
    required this.track,
    required this.onTogglePlay,
    required this.onDelete,
  });

  @override
  Widget build(BuildContext context) {
    final progress = track.positionSec / track.durationSec;

    return Card(
      child: Padding(
        padding: const EdgeInsets.all(12),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Row(
              children: [
                Expanded(
                  child: Text(
                    track.title,
                    style: const TextStyle(
                      fontSize: 16,
                      fontWeight: FontWeight.bold,
                    ),
                  ),
                ),
                Text(
                  '${_fmt(track.positionSec)} / ${_fmt(track.durationSec)}',
                  style: TextStyle(color: Colors.grey[600], fontSize: 12),
                ),
                IconButton(
                  icon: Icon(
                    track.isPlaying ? Icons.pause : Icons.play_arrow,
                    color: Colors.indigo,
                  ),
                  onPressed: onTogglePlay,
                ),
                IconButton(
                  icon: const Icon(Icons.close, size: 20),
                  onPressed: onDelete,
                ),
              ],
            ),
            const SizedBox(height: 8),
            // Прогресс каждый раз вычисляется из модели — своего состояния нет
            LinearProgressIndicator(
              value: progress,
              minHeight: 6,
              borderRadius: BorderRadius.circular(3),
            ),
          ],
        ),
      ),
    );
  }

  String _fmt(int sec) =>
      '${(sec ~/ 60).toString().padLeft(2, '0')}:${(sec % 60).toString().padLeft(2, '0')}';
}

class Track {
  final String id;
  final String title;
  final int durationSec;
  int positionSec = 0; // ← прогресс живёт в данных трека
  bool isPlaying = false;

  Track({required this.id, required this.title, required this.durationSec});
}
```
10. **Кастомный переключатель Switch:** Сделайте переключатели push-уведомлений в настройках стабильными при переключении системного языка.

<img width="328" height="717" alt="image" src="https://github.com/user-attachments/assets/0844ca26-989a-472d-bc9c-773efe4351b3" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: SettingsScreen(),
    debugShowCheckedModeBanner: false,
  );
}

class SettingsScreen extends StatefulWidget {
  const SettingsScreen({super.key});

  @override
  State<SettingsScreen> createState() => _SettingsScreenState();
}

class _SettingsScreenState extends State<SettingsScreen> {
  // Имитация смены системного языка: интерфейс полностью перерисовывается
  bool _isRussian = true;

  final settings = [
    PushSetting(id: 'news', labelRu: 'Новости и акции', labelEn: 'News & offers'),
    PushSetting(id: 'orders', labelRu: 'Статусы заказов', labelEn: 'Order updates'),
    PushSetting(id: 'chat', labelRu: 'Сообщения поддержки', labelEn: 'Support messages'),
  ];

  // Модель сама знает, какие подписи использовать, — локаль не влияет на state
  String _title(bool ru) => ru ? 'Настройки' : 'Settings';

  String _labelOf(PushSetting s) => _isRussian ? s.labelRu : s.labelEn;

  String _sectionHint(bool ru) => ru ? 'Push-уведомления' : 'Push notifications';

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(_title(_isRussian)),
        actions: [
          // Переключатель языка: вызывает полную перестройку интерфейса
          TextButton(
            onPressed: () => setState(() => _isRussian = !_isRussian),
            child: Text(_isRussian ? 'EN' : 'RU'),
          ),
        ],
      ),
      body: ListView(
        padding: const EdgeInsets.all(12),
        children: [
          Text(
            _sectionHint(_isRussian),
            style: const TextStyle(fontSize: 16, fontWeight: FontWeight.bold),
          ),
          const SizedBox(height: 8),
          ...settings.map((s) => SwitchTile(
                key: ValueKey(s.id), // ← плитка привязана к настройке, а не к позиции
                label: _labelOf(s), // подпись зависит от языка...
                value: s.isEnabled, // ...а состояние — только от модели
                onChanged: (v) => setState(() => s.isEnabled = v),
              )),
        ],
      ),
    );
  }
}

/// Переключатель не хранит своего состояния:
/// он показывает то, что пришло сверху, и возвращает изменение.
class SwitchTile extends StatelessWidget {
  final String label;
  final bool value;
  final ValueChanged<bool> onChanged;

  const SwitchTile({
    super.key,
    required this.label,
    required this.value,
    required this.onChanged,
  });

  @override
  Widget build(BuildContext context) {
    return Card(
      child: SwitchListTile(
        title: Text(label),
        value: value,
        onChanged: onChanged,
      ),
    );
  }
}

class PushSetting {
  final String id;
  final String labelRu;
  final String labelEn;
  bool isEnabled; // ← состояние живёт в модели, а не в виджете

  PushSetting({
    required this.id,
    required this.labelRu,
    required this.labelEn,
    this.isEnabled = false,
  });
}
```

### Блок 2: Динамические списки и ReorderableListView (11–20)

11. **Перетаскивание треков в плейлисте:** Реализуйте экран воспроизведения, где пользователь может менять порядок песен через `ReorderableListView` с `ValueKey`.

<img width="332" height="724" alt="image" src="https://github.com/user-attachments/assets/9650f403-2310-46dc-8cb1-53688cffa77b" />

```dart
import 'dart:async';
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: PlaylistScreen(),
    debugShowCheckedModeBanner: false,
  );
}

class PlaylistScreen extends StatefulWidget {
  const PlaylistScreen({super.key});

  @override
  State<PlaylistScreen> createState() => _PlaylistScreenState();
}

class _PlaylistScreenState extends State<PlaylistScreen> {
  final tracks = [
    Track(id: 't1', title: 'Летний дождь', artist: 'Анна Ветрова', durationSec: 180),
    Track(id: 't2', title: 'Городские огни', artist: 'Проект «Сигнал»', durationSec: 240),
    Track(id: 't3', title: 'Тихий вечер', artist: 'Марк Лукин', durationSec: 150),
    Track(id: 't4', title: 'Утро в горах', artist: 'Кварц', durationSec: 200),
    Track(id: 't5', title: 'Ночной трамвай', artist: 'ЛМН', durationSec: 220),
  ];

  Track? _current;
  bool _isPlaying = false;
  Timer? _ticker;

  bool get _isTickerActive => _ticker != null;

  void _ensureTicker() {
    if (_isTickerActive) return;
    _ticker = Timer.periodic(const Duration(seconds: 1), (_) {
      if (_current == null || !_isPlaying) return;
      setState(() {
        _current!.positionSec++;
        if (_current!.positionSec >= _current!.durationSec) {
          _playNext();
        }
      });
    });
  }

  void _playNext() {
    final index = tracks.indexOf(_current!);
    if (index < tracks.length - 1) {
      _current = tracks[index + 1];
      _current!.positionSec = 0;
    } else {
      _current!.positionSec = _current!.durationSec;
      _isPlaying = false;
      _ticker?.cancel();
      _ticker = null;
    }
  }

  void _playTrack(Track track) {
    setState(() {
      _current = track;
      _isPlaying = true;
    });
    _ensureTicker();
  }

  void _togglePlayPause() {
    setState(() => _isPlaying = !_isPlaying);
    if (_isPlaying) _ensureTicker();
  }

  void _onReorder(int oldIndex, int newIndex) {
    setState(() {
      // Особенность Flutter: при перетаскивании вниз индекс смещён на 1
      if (oldIndex < newIndex) newIndex -= 1;
      final item = tracks.removeAt(oldIndex);
      tracks.insert(newIndex, item);
    });
    // Ничего дополнительно делать не нужно: _current — это объект трека,
    // поэтому «играющая» песня остаётся той же, где бы она ни стояла в списке
  }

  @override
  void dispose() {
    _ticker?.cancel();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Плейлист')),
      body: Column(
        children: [
          // Мини-плеер
          if (_current != null) _MiniPlayer(
            track: _current!,
            isPlaying: _isPlaying,
            onTogglePlayPause: _togglePlayPause,
          ),
          Expanded(
            child: ReorderableListView.builder(
              padding: const EdgeInsets.only(bottom: 16),
              itemCount: tracks.length,
              itemBuilder: (context, index) {
                final track = tracks[index];
                final isCurrent = identical(track, _current);
                return TrackTile(
                  key: ValueKey(track.id), // ← привязка плитки к треку
                  track: track,
                  isCurrent: isCurrent,
                  isPlaying: isCurrent && _isPlaying,
                  onTap: () => _playTrack(track),
                );
              },
              onReorder: _onReorder,
            ),
          ),
        ],
      ),
    );
  }
}

class TrackTile extends StatelessWidget {
  final Track track;
  final bool isCurrent;
  final bool isPlaying;
  final VoidCallback onTap;

  const TrackTile({
    super.key,
    required this.track,
    required this.isCurrent,
    required this.isPlaying,
    required this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    return ListTile(
      // ReorderableListView требует, чтобы handle был у каждой строки
      leading: ReorderableDragStartListener(
        index: int.parse(track.id.substring(1)) - 1,
        child: const Icon(Icons.drag_indicator),
      ),
      title: Text(
        track.title,
        style: TextStyle(
          fontWeight: isCurrent ? FontWeight.bold : FontWeight.normal,
          color: isCurrent ? Colors.indigo : null,
        ),
      ),
      subtitle: Text(track.artist),
      trailing: Row(
        mainAxisSize: MainAxisSize.min,
        children: [
          Text(
            '${_fmt(track.positionSec)} / ${_fmt(track.durationSec)}',
            style: TextStyle(color: Colors.grey[600], fontSize: 12),
          ),
          IconButton(
            icon: Icon(
              isCurrent && isPlaying ? Icons.pause : Icons.play_arrow,
              color: Colors.indigo,
            ),
            onPressed: onTap,
          ),
        ],
      ),
      onTap: onTap,
    );
  }

  String _fmt(int sec) =>
      '${(sec ~/ 60).toString().padLeft(2, '0')}:${(sec % 60).toString().padLeft(2, '0')}';
}

class _MiniPlayer extends StatelessWidget {
  final Track track;
  final bool isPlaying;
  final VoidCallback onTogglePlayPause;

  const _MiniPlayer({
    required this.track,
    required this.isPlaying,
    required this.onTogglePlayPause,
  });

  @override
  Widget build(BuildContext context) {
    return Container(
      color: Colors.indigo.shade50,
      padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 8),
      child: Column(
        children: [
          Row(
            children: [
              const Icon(Icons.music_note, color: Colors.indigo),
              const SizedBox(width: 8),
              Expanded(
                child: Text(
                  '${track.title} — ${track.artist}',
                  overflow: TextOverflow.ellipsis,
                  style: const TextStyle(fontWeight: FontWeight.bold),
                ),
              ),
              IconButton(
                icon: Icon(isPlaying ? Icons.pause : Icons.play_arrow),
                onPressed: onTogglePlayPause,
              ),
            ],
          ),
          LinearProgressIndicator(
            value: track.positionSec / track.durationSec,
            minHeight: 4,
          ),
        ],
      ),
    );
  }
}

class Track {
  final String id;
  final String title;
  final String artist;
  final int durationSec;
  int positionSec = 0; // прогресс живёт в модели трека

  Track({
    required this.id,
    required this.title,
    required this.artist,
    required this.durationSec,
  });
}
```
12. **Канбан-доска (Перемещение между колонками):** Сделайте перетаскивание задач между колонками «В работе» и «Готово» без потери данных карточки.

<img width="332" height="719" alt="image" src="https://github.com/user-attachments/assets/d311f9e5-672d-4f32-8876-6be3a68c9ac8" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: KanbanScreen(),
    debugShowCheckedModeBanner: false,
  );
}

class KanbanScreen extends StatefulWidget {
  const KanbanScreen({super.key});

  @override
  State<KanbanScreen> createState() => _KanbanScreenState();
}

class _KanbanScreenState extends State<KanbanScreen> {
  final inWork = <Task>[
    Task(id: 'k1', title: 'Сверстать главную', description: 'Блоки: шапка, баннер, каталог', date: '7 дек'),
    Task(id: 'k2', title: 'Правки по корзине', description: 'Не сбрасывать способ доставки', date: '7 дек'),
    Task(id: 'k3', title: 'Фильтр каталога', description: 'Звёзды рейтинга не должны съезжать', date: '8 дек'),
  ];

  final done = <Task>[
    Task(id: 'k4', title: 'Аккордеоны в базе знаний', description: 'Состояние раскрытия — в модели', date: '5 дек'),
  ];

  // Единственная операция переноса: перемещаем ОБЪЕКТ, ничего не пересоздаём
  void _moveTask(Task task, bool toDone) {
    setState(() {
      inWork.removeWhere((t) => identical(t, task));
      done.removeWhere((t) => identical(t, task));
      toDone ? done.add(task) : inWork.add(task);
    });
  }

  void _onReorder(List<Task> column, int oldIndex, int newIndex) {
    setState(() {
      if (oldIndex < newIndex) newIndex -= 1;
      final item = column.removeAt(oldIndex);
      column.insert(newIndex, item);
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Канбан-доска')),
      body: Row(
        children: [
          _Column(
            title: 'В работе',
            tasks: inWork,
            color: Colors.blue.shade50,
            onReorder: (o, n) => _onReorder(inWork, o, n),
            onMove: (t) => _moveTask(t, true),
          ),
          const VerticalDivider(width: 1),
          _Column(
            title: 'Готово',
            tasks: done,
            color: Colors.green.shade50,
            onReorder: (o, n) => _onReorder(done, o, n),
            onMove: (t) => _moveTask(t, false),
          ),
        ],
      ),
    );
  }
}

class _Column extends StatelessWidget {
  final String title;
  final List<Task> tasks;
  final Color color;
  final void Function(int, int) onReorder;
  final ValueChanged<Task> onMove;

  const _Column({
    required this.title,
    required this.tasks,
    required this.color,
    required this.onReorder,
    required this.onMove,
  });

  @override
  Widget build(BuildContext context) {
    return Expanded(
      child: DragTarget<Task>(
        onWillAcceptWithDetails: (details) => true,
        onAcceptWithDetails: (details) => onMove(details.data),
        builder: (context, candidates, rejected) {
          return Container(
            color: candidates.isNotEmpty
                ? color.withAlpha(200) // подсветка, когда карточку тащат над колонкой
                : color,
            padding: const EdgeInsets.all(8),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.stretch,
              children: [
                Padding(
                  padding: const EdgeInsets.symmetric(vertical: 4, horizontal: 4),
                  child: Text(
                    '$title (${tasks.length})',
                    style: const TextStyle(
                      fontSize: 16,
                      fontWeight: FontWeight.bold,
                    ),
                  ),
                ),
                Expanded(
                  child: ReorderableListView(
                    buildDefaultDragHandles: false,
                    padding: const EdgeInsets.only(bottom: 8),
                    children: [
                      for (var i = 0; i < tasks.length; i++)
                        TaskCard(
                          key: ValueKey(tasks[i].id), // ← карточка привязана к задаче
                          task: tasks[i],
                          dragIndex: i,
                        ),
                    ],
                    onReorder: onReorder,
                  ),
                ),
              ],
            ),
          );
        },
      ),
    );
  }
}

class TaskCard extends StatelessWidget {
  final Task task;
  final int dragIndex;

  const TaskCard({super.key, required this.task, required this.dragIndex});

  @override
  Widget build(BuildContext context) {
    // Данные карточки берём целиком из объекта — при переносе ничего не теряется
    return Padding(
      padding: const EdgeInsets.only(bottom: 8),
      child: Draggable<Task>(
        data: task,
        feedback: _card(shadow: true),
        childWhenDragging: _card(opacity: 0.3),
        child: _card(),
      ),
    );
  }

  Widget _card({double? opacity, bool shadow = false}) {
    return Opacity(
      opacity: opacity ?? 1.0,
      child: Container(
        decoration: BoxDecoration(
          color: Colors.white,
          borderRadius: BorderRadius.circular(8),
          boxShadow: shadow
              ? [BoxShadow(color: Colors.black.withAlpha(60), blurRadius: 8)]
              : null,
        ),
        padding: const EdgeInsets.all(12),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text(
              task.title,
              style: const TextStyle(fontWeight: FontWeight.bold, fontSize: 15),
            ),
            const SizedBox(height: 4),
            Text(
              task.description,
              style: TextStyle(fontSize: 12, color: Colors.grey[700]),
            ),
            const SizedBox(height: 8),
            Row(
              children: [
                ReorderableDragStartListener(
                  index: dragIndex,
                  child: const Icon(Icons.drag_indicator, size: 20, color: Colors.grey),
                ),
                const Spacer(),
                Text(
                  task.date,
                  style: TextStyle(fontSize: 11, color: Colors.grey[500]),
                ),
              ],
            ),
          ],
        ),
      ),
    );
  }
}

class Task {
  final String id;
  final String title;
  final String description;
  final String date;

  Task({
    required this.id,
    required this.title,
    required this.description,
    required this.date,
  });
}
```
13. **Список с удалением свайпом (Dismissible):** Настройте удаление писем из почтового ящика через `Dismissible` с обязательной привязкой `Key`.

<img width="328" height="715" alt="image" src="https://github.com/user-attachments/assets/0d14cc86-9d82-45ae-930e-fba088ede8ac" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});
  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: InboxScreen(),
    debugShowCheckedModeBanner: false,
  );
}

class InboxScreen extends StatefulWidget {
  const InboxScreen({super.key});
  @override
  State<InboxScreen> createState() => _InboxScreenState();
}

class _InboxScreenState extends State<InboxScreen> {
  final mails = [
    Mail(id: 'm1', sender: 'Магазин «Быт»', subject: 'Ваш заказ №4512', preview: 'Посылка ожидает выдачи', time: '10:24'),
    Mail(id: 'm2', sender: 'Анна Ветрова', subject: 'Отчёт за ноябрь', preview: 'Добрый день, вот отчёт...', time: '09:12'),
    Mail(id: 'm3', sender: 'Мой банк', subject: 'Кэшбэк начислен', preview: 'Возвращено 347 ₽', time: 'вчера'),
    Mail(id: 'm4', sender: 'Курсы англ.', subject: 'Урок перенесён', preview: 'В четверг в 18:00', time: 'вчера'),
  ];

  void _remove(Mail mail) {
    setState(() => mails.removeWhere((m) => identical(m, mail)));

    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: Text('Удалено: «${mail.subject}»'),
        duration: const Duration(seconds: 4),
        action: SnackBarAction(
          label: 'Отменить',
          onPressed: () => setState(() => mails.insert(0, mail)),
        ),
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Входящие (${mails.length})')),
      body: mails.isEmpty
          ? const Center(child: Text('Писем нет'))
          : ListView.builder(
              itemCount: mails.length,
              itemBuilder: (context, index) {
                final mail = mails[index];
                return Dismissible(
                  key: ValueKey(mail.id), // ← привязка к объекту, а не к индексу
                  direction: DismissDirection.endToStart,
                  background: Container(
                    alignment: Alignment.centerRight,
                    color: Colors.red,
                    child: const Icon(Icons.delete, color: Colors.white),
                  ),
                  onDismissed: (_) => _remove(mail), // только объект, без индекса
                  child: ListTile(
                    title: Text(mail.subject, style: const TextStyle(fontWeight: FontWeight.bold)),
                    subtitle: Text('${mail.sender} · ${mail.preview}'),
                    trailing: Text(mail.time, style: TextStyle(fontSize: 12, color: Colors.grey[600])),
                  ),
                );
              },
            ),
    );
  }
}

class Mail {
  final String id, sender, subject, preview, time;
  const Mail({required this.id, required this.sender, required this.subject, required this.preview, required this.time});
}
```
14. **Пакетное удаление выбранных строк:** Реализуйте удаление сразу 5 выделенных галочками позиций из каталога без смещения оставшихся чекбоксов.



```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});
  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: CatalogScreen(),
    debugShowCheckedModeBanner: false,
  );
}

class CatalogScreen extends StatefulWidget {
  const CatalogScreen({super.key});
  @override
  State<CatalogScreen> createState() => _CatalogScreenState();
}

class _CatalogScreenState extends State<CatalogScreen> {
  final items = List.generate(
    12,
    (i) => CatalogItem(
      id: 'p$i',
      name: 'Товар №${i + 1}',
      price: 250 + i * 70,
    ),
  );

  // Выбор — по ID объектов, а не по индексам: после удаления позиций
  // он остаётся привязан к товарам, а не к строкам списка
  final selectedIds = <String>{};

  void _toggle(String id) {
    setState(() {
      selectedIds.contains(id) ? selectedIds.remove(id) : selectedIds.add(id);
    });
  }

  void _deleteSelected() {
    setState(() {
      // Удаляем по id — оставшиеся объекты не трогаем
      items.removeWhere((i) => selectedIds.contains(i.id));
      selectedIds.clear();
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(
          selectedIds.isEmpty
              ? 'Каталог (${items.length})'
              : 'Выбрано: ${selectedIds.length}',
        ),
        actions: [
          IconButton(
            icon: Icon(
              Icons.delete_sweep,
              color: selectedIds.isEmpty ? Colors.grey : Colors.red,
            ),
            tooltip: 'Удалить выбранные',
            onPressed: selectedIds.isEmpty ? null : _deleteSelected,
          ),
        ],
      ),
      body: ListView.builder(
        itemCount: items.length,
        itemBuilder: (context, index) {
          final item = items[index];
          return CheckboxListTile(
            key: ValueKey(item.id), // ← строка привязана к товару, а не к позиции
            value: selectedIds.contains(item.id), // ← читаем по id
            onChanged: (_) => _toggle(item.id),
            title: Text(item.name),
            subtitle: Text('${item.price} ₽'),
          );
        },
      ),
    );
  }
}

class CatalogItem {
  final String id;
  final String name;
  final int price;

  const CatalogItem({
    required this.id,
    required this.name,
    required this.price,
  });
}
```
15. **Двумерная сетка с перестановкой плиток:** Сверстайте дашборд виджетов главного экрана с возможностью изменения расположения плиток.

<img width="329" height="715" alt="image" src="https://github.com/user-attachments/assets/b0d52822-c7ce-495c-ba36-0319dbef457f" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});
  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: DashboardScreen(),
    debugShowCheckedModeBanner: false,
  );
}

class DashboardScreen extends StatefulWidget {
  const DashboardScreen({super.key});
  @override
  State<DashboardScreen> createState() => _DashboardScreenState();
}

class _DashboardScreenState extends State<DashboardScreen> {
  final tiles = [
    DashboardTile(id: 'weather', icon: Icons.cloud, title: 'Погода', note: '+3 °C'),
    DashboardTile(id: 'steps', icon: Icons.directions_walk, title: 'Шаги', note: '7 412'),
    DashboardTile(id: 'notes', icon: Icons.sticky_note_2, title: 'Заметки', note: '12 записей', isWide: true),
    DashboardTile(id: 'calendar', icon: Icons.calendar_month, title: 'Календарь', note: '2 встречи'),
    DashboardTile(id: 'wallet', icon: Icons.account_balance_wallet, title: 'Кошелёк', note: '24 800 ₽'),
    DashboardTile(id: 'news', icon: Icons.article, title: 'Новости', note: '5 новых'),
  ];

  // Меняем местами именно объекты
  void _swap(DashboardTile dragged, DashboardTile target) {
    setState(() {
      final a = tiles.indexWhere((t) => identical(t, dragged));
      final b = tiles.indexWhere((t) => identical(t, target));
      if (a == -1 || b == -1 || a == b) return;
      final tmp = tiles[a];
      tiles[a] = tiles[b];
      tiles[b] = tmp;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Дашборд')),
      body: SingleChildScrollView(
        padding: const EdgeInsets.all(12),
        child: Wrap(
          spacing: 12,
          runSpacing: 12,
          children: [
            for (final tile in tiles)
              TileCard(
                key: ValueKey(tile.id), // ← плитка привязана к объекту
                tile: tile,
                onDropped: _swap,
              ),
          ],
        ),
      ),
    );
  }
}

class TileCard extends StatelessWidget {
  final DashboardTile tile;
  final void Function(DashboardTile dragged, DashboardTile target) onDropped;

  const TileCard({
    super.key,
    required this.tile,
    required this.onDropped,
  });

  @override
  Widget build(BuildContext context) {
    return DragTarget<DashboardTile>(
      onWillAcceptWithDetails: (d) => !identical(d.data, tile),
      onAcceptWithDetails: (d) => onDropped(d.data, tile), // dragged → target
      builder: (context, candidates, rejected) {
        final hovered = candidates.isNotEmpty;
        return Draggable<DashboardTile>(
          data: tile,
          feedback: _tile(shadow: true),
          childWhenDragging: _tile(opacity: 0.3),
          child: _tile(highlight: hovered),
        );
      },
    );
  }

  Widget _tile({double opacity = 1, bool shadow = false, bool highlight = false}) {
    return Opacity(
      opacity: opacity,
      child: Container(
        width: tile.isWide ? 300 : 144,
        height: 120,
        decoration: BoxDecoration(
          color: highlight ? Colors.indigo.shade100 : Colors.indigo.shade50,
          borderRadius: BorderRadius.circular(14),
          border: Border.all(
            color: highlight ? Colors.indigo : Colors.transparent,
            width: 2,
          ),
          boxShadow: shadow
              ? [BoxShadow(color: Colors.black.withAlpha(60), blurRadius: 12)]
              : null,
        ),
        padding: const EdgeInsets.all(14),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          mainAxisAlignment: MainAxisAlignment.spaceBetween,
          children: [
            Row(
              children: [
                Icon(tile.icon, color: Colors.indigo, size: 26),
                const Spacer(),
                Icon(Icons.drag_indicator, size: 18, color: Colors.indigo.shade300),
              ],
            ),
            Text(
              tile.note,
              style: const TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
            ),
            Text(
              tile.title,
              style: TextStyle(fontSize: 13, color: Colors.grey[700]),
            ),
          ],
        ),
      ),
    );
  }
}

class DashboardTile {
  final String id;
  final IconData icon;
  final String title;
  final String note;
  final bool isWide;

  const DashboardTile({
    required this.id,
    required this.icon,
    required this.title,
    required this.note,
    this.isWide = false,
  });
}
```
16. **Сортировка каталога по 3 критериям:** Реализуйте переключение сортировки списка товаров (по цене, по рейтингу, по новизне) с гарантией сохранения локального состояния избранного.

<img width="331" height="716" alt="image" src="https://github.com/user-attachments/assets/cb33b411-2338-4be0-8753-78b38dd829d5" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});
  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: CatalogScreen(),
    debugShowCheckedModeBanner: false,
  );
}

enum SortBy { price, rating, novelty }

class CatalogScreen extends StatefulWidget {
  const CatalogScreen({super.key});
  @override
  State<CatalogScreen> createState() => _CatalogScreenState();
}

class _CatalogScreenState extends State<CatalogScreen> {
  final items = [
    Product(id: 'p1', name: 'Термокружка', price: 990, rating: 4.8, addedDaysAgo: 30),
    Product(id: 'p2', name: 'Наушники', price: 5490, rating: 4.5, addedDaysAgo: 3),
    Product(id: 'p3', name: 'Кофемолка', price: 2490, rating: 4.9, addedDaysAgo: 120),
    Product(id: 'p4', name: 'Фонарик', price: 590, rating: 4.1, addedDaysAgo: 7),
    Product(id: 'p5', name: 'Пауэрбанк', price: 1790, rating: 4.7, addedDaysAgo: 14),
    Product(id: 'p6', name: 'Держатель', price: 350, rating: 3.9, addedDaysAgo: 1),
  ];

  // Избранное — множество ID: живёт вне порядка списка
  final favoriteIds = <String>{};

  SortBy _sortBy = SortBy.price;

  List<Product> get sortedItems {
    final list = List.of(items); // копия ссылок, объекты те же
    switch (_sortBy) {
      case SortBy.price:
        list.sort((a, b) => a.price.compareTo(b.price));
      case SortBy.rating:
        list.sort((a, b) => b.rating.compareTo(a.rating)); // рейтинг — по убыванию
      case SortBy.novelty:
        list.sort((a, b) => a.addedDaysAgo.compareTo(b.addedDaysAgo)); // новизна — старые «давно» вниз
    }
    return list;
  }

  void _toggleFavorite(Product p) {
    setState(() {
      favoriteIds.contains(p.id) ? favoriteIds.remove(p.id) : favoriteIds.add(p.id);
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Каталог')),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 8),
            child: SegmentedButton<SortBy>(
              segments: const [
                ButtonSegment(value: SortBy.price, label: Text('Цена')),
                ButtonSegment(value: SortBy.rating, label: Text('Рейтинг')),
                ButtonSegment(value: SortBy.novelty, label: Text('Новизна')),
              ],
              selected: {_sortBy},
              onSelectionChanged: (s) => setState(() => _sortBy = s.first),
            ),
          ),
          Expanded(
            child: ListView.builder(
              itemCount: sortedItems.length,
              itemBuilder: (context, index) {
                final product = sortedItems[index];
                return ProductTile(
                  key: ValueKey(product.id), // ← строка привязана к товару
                  product: product,
                  isFavorite: favoriteIds.contains(product.id), // ← читаем по id
                  onToggleFavorite: () => _toggleFavorite(product),
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}

class ProductTile extends StatelessWidget {
  final Product product;
  final bool isFavorite;
  final VoidCallback onToggleFavorite;

  const ProductTile({
    super.key,
    required this.product,
    required this.isFavorite,
    required this.onToggleFavorite,
  });

  @override
  Widget build(BuildContext context) {
    return ListTile(
      leading: CircleAvatar(child: Text(product.name[0])),
      title: Text(product.name, style: const TextStyle(fontWeight: FontWeight.bold)),
      subtitle: Text('★ ${product.rating.toStringAsFixed(1)} · добавлен ${product.addedDaysAgo} дн. назад'),
      trailing: Row(
        mainAxisSize: MainAxisSize.min,
        children: [
          Text(
            '${product.price} ₽',
            style: const TextStyle(fontWeight: FontWeight.bold, fontSize: 15),
          ),
          IconButton(
            icon: Icon(
              isFavorite ? Icons.favorite : Icons.favorite_border,
              color: isFavorite ? Colors.red : Colors.grey,
            ),
            onPressed: onToggleFavorite,
          ),
        ],
      ),
    );
  }
}

class Product {
  final String id;
  final String name;
  final int price;
  final double rating;
  final int addedDaysAgo;

  const Product({
    required this.id,
    required this.name,
    required this.price,
    required this.rating,
    required this.addedDaysAgo,
  });
}
```
17. **Анимированное добавление строки в начало:** Добавьте новый элемент на нулевой индекс списка без визуальных скачков старых элементов.

<img width="331" height="714" alt="image" src="https://github.com/user-attachments/assets/cbb816f7-ced3-4ffb-b91c-17bd4d6402a4" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});
  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: NewsScreen(),
    debugShowCheckedModeBanner: false,
  );
}

class NewsScreen extends StatefulWidget {
  const NewsScreen({super.key});
  @override
  State<NewsScreen> createState() => _NewsScreenState();
}

class _NewsScreenState extends State<NewsScreen> {
  final _listKey = GlobalKey<AnimatedListState>();
  var _counter = 0;

  final items = <NewsItem>[
    NewsItem(id: 'n1', title: 'Обновление приложения', body: 'Исправлены ошибки и ускорен запуск', time: '09:00'),
    NewsItem(id: 'n2', title: 'Новая функция профиля', body: 'Теперь можно добавить вторую почту', time: 'вчера'),
  ];

  // Вставка на нулевой индекс: сначала обновляем данные, потом сообщаем списку
  void _addAtTop() {
    _counter++;
    final item = NewsItem(
      id: 'n-new$_counter',
      title: 'Новость №$_counter',
      body: 'Свежая запись, добавленная в начало списка',
      time: 'только что',
    );
    setState(() => items.insert(0, item)); // данные
    _listKey.currentState!.insertItem(0);  // анимация появления на позиции 0
  }

  // Удаление — для симметрии: забираем объект ДО removeAt и отдаем его в анимацию
  void _removeAt(int index) {
    final removed = items.removeAt(index);
    _listKey.currentState!.removeItem(
      index,
      (context, animation) => _tile(removed, animation),
      duration: const Duration(milliseconds: 300),
    );
  }

  Widget _tile(NewsItem item, Animation<double> animation) {
    // Появление сверху: элемент «вырастает» по высоте и въезжает с лёгким сдвигом
    final offset = Tween<Offset>(
      begin: const Offset(0, -0.3),
      end: Offset.zero,
    ).animate(CurvedAnimation(parent: animation, curve: Curves.easeOut));

    return SizeTransition(
      sizeFactor: animation, // ← именно это двигает старые строки плавно, а не рывком
      child: SlideTransition(
        position: offset,
        child: FadeTransition(
          opacity: animation,
          child: Card(
            margin: const EdgeInsets.symmetric(horizontal: 12, vertical: 6),
            child: ListTile(
              title: Text(
                item.title,
                style: const TextStyle(fontWeight: FontWeight.bold),
              ),
              subtitle: Text(item.body),
              trailing: Row(
                mainAxisSize: MainAxisSize.min,
                children: [
                  Text(item.time, style: TextStyle(fontSize: 12, color: Colors.grey[600])),
                  IconButton(
                    icon: const Icon(Icons.close, size: 20),
                    onPressed: () {
                      final i = items.indexOf(item);
                      if (i != -1) _removeAt(i);
                    },
                  ),
                ],
              ),
            ),
          ),
        ),
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Лента новостей')),
      body: AnimatedList(
        key: _listKey, // ← список и данные связаны через один ключ
        initialItemCount: items.length,
        padding: const EdgeInsets.only(top: 8, bottom: 16),
        itemBuilder: (context, index, animation) => _tile(items[index], animation),
      ),
      floatingActionButton: FloatingActionButton.extended(
        onPressed: _addAtTop,
        icon: const Icon(Icons.add),
        label: const Text('Новость'),
      ),
    );
  }
}

class NewsItem {
  final String id;
  final String title;
  final String body;
  final String time;

  const NewsItem({
    required this.id,
    required this.title,
    required this.body,
    required this.time,
  });
}
```
18. **Многоуровневый древовидный список:** Сверстайте иерархический каталог категорий с поддержкой сворачивания папок через `ObjectKey`.

<img width="330" height="718" alt="image" src="https://github.com/user-attachments/assets/8ba30e5f-862d-41eb-b683-53897bc12d55" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});
  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: CatalogTreeScreen(),
    debugShowCheckedModeBanner: false,
  );
}

class CatalogTreeScreen extends StatefulWidget {
  const CatalogTreeScreen({super.key});
  @override
  State<CatalogTreeScreen> createState() => _CatalogTreeScreenState();
}

class _CatalogTreeScreenState extends State<CatalogTreeScreen> {
  final root = CategoryNode(
    id: 'root',
    title: 'Стройматериалы',
    children: [
      CategoryNode(
        id: 'electric',
        title: 'Электрика',
        children: [
          CategoryNode(
            id: 'electric-equipment',
            title: 'Оборудование', // такое же имя, как у сантехнической
            children: [
              CategoryNode(id: 'shield', title: 'Щитки'),
              CategoryNode(id: 'meter', title: 'Счётчики'),
            ],
          ),
          CategoryNode(id: 'cable', title: 'Кабель'),
          CategoryNode(id: 'switch', title: 'Выключатели'),
        ],
      ),
      CategoryNode(
        id: 'plumbing',
        title: 'Сантехника',
        children: [
          CategoryNode(
            id: 'plumbing-equipment',
            title: 'Оборудование',
            children: [
              CategoryNode(id: 'pump', title: 'Насосы'),
              CategoryNode(id: 'boiler', title: 'Водонагреватели'),
            ],
          ),
          CategoryNode(id: 'pipe', title: 'Трубы'),
        ],
      ),
      CategoryNode(id: 'paint', title: 'Краски'),
    ],
  );

  // Раскрытые папки — множество ОБЪЕКТОВ: состояние привязано к узлу,
  // а не к названию и не к индексу
  final expanded = <CategoryNode>{};

  void _toggle(CategoryNode node) {
    setState(() {
      expanded.contains(node) ? expanded.remove(node) : expanded.add(node);
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Каталог категорий'),
        actions: [
          IconButton(
            icon: const Icon(Icons.expand_more),
            tooltip: 'Раскрыть всё',
            onPressed: () => setState(() => _collectFolders(root, expanded)),
          ),
          IconButton(
            icon: const Icon(Icons.expand_less),
            tooltip: 'Свернуть всё',
            onPressed: () => setState(() => expanded.clear()),
          ),
        ],
      ),
      body: ListView(
        padding: const EdgeInsets.symmetric(vertical: 8),
        children: [
          // ObjectKey по узлу: даже одноимённые папки — разные элементы дерева
          _buildNode(root, depth: 0),
        ],
      ),
    );
  }

  void _collectFolders(CategoryNode node, Set<CategoryNode> out) {
    if (!node.isLeaf) out.add(node);
    for (final child in node.children) {
      _collectFolders(child, out);
    }
  }

  Widget _buildNode(CategoryNode node, {required int depth}) {
    final isFolder = !node.isLeaf;
    final isOpen = expanded.contains(node);

    final tile = ListTile(
      contentPadding: EdgeInsets.only(left: 16.0 + depth * 24.0, right: 16.0),
      leading: isFolder
          ? Icon(
              isOpen ? Icons.folder_open : Icons.folder,
              color: Colors.indigo,
            )
          : Icon(Icons.description, color: Colors.grey[500]),
      title: Text(
        node.title,
        style: TextStyle(
          fontWeight: isFolder ? FontWeight.bold : FontWeight.normal,
        ),
      ),
      trailing: isFolder
          ? Icon(isOpen ? Icons.expand_less : Icons.expand_more)
          : Text('${node.count}'),
      onTap: isFolder ? () => _toggle(node) : null,
    );

    return Column(
      key: ObjectKey(node), // ← ключ по идентичности узла
      children: [
        tile,
        AnimatedCrossFade(
          duration: const Duration(milliseconds: 200),
          crossFadeState: isOpen ? CrossFadeState.showSecond : CrossFadeState.showFirst,
          firstChild: const SizedBox(width: double.infinity),
          secondChild: Column(
            children: [
              for (final child in node.children) _buildNode(child, depth: depth + 1),
            ],
          ),
        ),
      ],
    );
  }
}

class CategoryNode {
  final String id;
  final String title;
  final List<CategoryNode> children;

  const CategoryNode({
    required this.id,
    required this.title,
    this.children = const [],
  });

  bool get isLeaf => children.isEmpty;
  int get count => children.length;
}
```
19. **Карусель промо-баннеров с автопрокруткой:** Сохраните текущий индекс выбранного слайда при обновлении данных с сервера.

<img width="329" height="715" alt="image" src="https://github.com/user-attachments/assets/465b6c29-ebc1-420a-917b-479225be029a" />

```dart
import 'dart:async';
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});
  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: PromoScreen(),
    debugShowCheckedModeBanner: false,
  );
}

class PromoScreen extends StatefulWidget {
  const PromoScreen({super.key});
  @override
  State<PromoScreen> createState() => _PromoScreenState();
}

class _PromoScreenState extends State<PromoScreen> {
  final _controller = PageController(viewportFraction: 0.85);
  Timer? _timer;

  // Баннеры — объекты; порядок задаёт их расположение в карусели
  var banners = <Banner>[
    Banner(id: 'b1', title: 'Скидки на зимнюю обувь', subtitle: 'до 40%', color: Colors.indigo),
    Banner(id: 'b2', title: 'Доставка за 2 часа', subtitle: 'по городу бесплатно', color: Colors.teal),
    Banner(id: 'b3', title: 'Кэшбэк 10%', subtitle: 'на первую покупку', color: Colors.deepOrange),
  ];

  // Текущий слайд — по ID баннера, а не по индексу страницы
  String _currentId = 'b1';

  @override
  void initState() {
    super.initState();
    _timer = Timer.periodic(const Duration(seconds: 4), (_) => _nextPage());
  }

  @override
  void dispose() {
    _timer?.cancel();
    _controller.dispose();
    super.dispose();
  }

  void _nextPage() {
    if (!_controller.hasClients) return;
    final page = _controller.page ?? 0;
    final next = ((page + 1).round()) % banners.length;
    _controller.animateToPage(
      next,
      duration: const Duration(milliseconds: 400),
      curve: Curves.easeInOut,
    );
  }

  // Имитация обновления с сервера: пришёл новый список, где
  // новый баннер вставлен В НАЧАЛО (индексы сдвинулись!)
  Future<void> _refresh() async {
    final serverData = [
      Banner(id: 'b0', title: 'Чёрная пятница', subtitle: 'стартует сегодня', color: Colors.purple),
      // id b1, b2, b3 — те же объекты переиспользуем, данные не пересоздаём
      banners.firstWhere((b) => b.id == 'b1'),
      banners.firstWhere((b) => b.id == 'b2'),
      banners.firstWhere((b) => b.id == 'b3'),
      banners.firstWhere((b) => b.id == 'b4'),
    ];

    setState(() => banners = serverData);

    // После перестройки возвращаем карусель на слайд с тем же ID.
    // Если бы хранили индекс, после вставки в начало показывался бы другой баннер
    WidgetsBinding.instance.addPostFrameCallback((_) {
      if (!_controller.hasClients) return;
      final newIndex = banners.indexWhere((b) => b.id == _currentId);
      if (newIndex != -1 && _controller.page?.round() != newIndex) {
        _controller.jumpToPage(newIndex);
      }
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Промо-баннеры'),
        actions: [
          IconButton(
            icon: const Icon(Icons.cloud_download),
            tooltip: 'Обновить с сервера',
            onPressed: _refresh,
          ),
        ],
      ),
      body: Column(
        children: [
          Expanded(
            child: PageView.builder(
              controller: _controller,
              itemCount: banners.length,
              onPageChanged: (index) {
                setState(() => _currentId = banners[index].id); // ← привязка к объекту
              },
              itemBuilder: (context, index) {
                final banner = banners[index];
                return Padding(
                  padding: const EdgeInsets.symmetric(horizontal: 8, vertical: 24),
                  child: Container(
                    decoration: BoxDecoration(
                      color: banner.color,
                      borderRadius: BorderRadius.circular(20),
                    ),
                    padding: const EdgeInsets.all(24),
                    child: Column(
                      mainAxisAlignment: MainAxisAlignment.center,
                      crossAxisAlignment: CrossAxisAlignment.start,
                      children: [
                        Text(
                          banner.title,
                          style: const TextStyle(
                            color: Colors.white,
                            fontSize: 22,
                            fontWeight: FontWeight.bold,
                          ),
                        ),
                        const SizedBox(height: 8),
                        Text(
                          banner.subtitle,
                          style: TextStyle(color: Colors.white.withAlpha(220), fontSize: 16),
                        ),
                      ],
                    ),
                  ),
                );
              },
            ),
          ),
          // Индикатор точек — активная точка тоже по ID, а не по индексу
          Padding(
            padding: const EdgeInsets.only(bottom: 24),
            child: Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                for (final banner in banners)
                  Container(
                    width: 8,
                    height: 8,
                    margin: const EdgeInsets.symmetric(horizontal: 4),
                    decoration: BoxDecoration(
                      shape: BoxShape.circle,
                      color: banner.id == _currentId ? Colors.indigo : Colors.grey.shade300,
                    ),
                  ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}

class Banner {
  final String id;
  final String title;
  final String subtitle;
  final Color color;

  const Banner({
    required this.id,
    required this.title,
    required this.subtitle,
    required this.color,
  });
}
```
20. **Список сообщений чата с пагинацией:** Подгружайте историю сообщений вверх без сброса выделения текста и фокуса клавиатуры.

<img width="330" height="717" alt="image" src="https://github.com/user-attachments/assets/bcf3a3b3-c507-4738-80e0-4f438a4e8f6e" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});
  @override
  Widget build(BuildContext context) =>
      const MaterialApp(home: ChatScreen(), debugShowCheckedModeBanner: false);
}

class ChatScreen extends StatefulWidget {
  const ChatScreen({super.key});
  @override
  State<ChatScreen> createState() => _ChatScreenState();
}

class _ChatScreenState extends State<ChatScreen> {
  final _scroll = ScrollController();
  final _focus = FocusNode();
  final _input = TextEditingController();
  var _counter = 0;

  // Не final: список растёт при подгрузке и отправке
  var messages = <Message>[
    Message(id: 'm1', text: 'Стартовый кусок истории.', mine: false),
    Message(id: 'm2', text: 'Привет, как дела?', mine: true),
    Message(id: 'm3', text: 'Нормально. А у тебя?', mine: false),
    Message(id: 'm4', text: 'Тоже хорошо. Посмотри, что было раньше.', mine: true),
    Message(id: 'm5', text: 'Это самое старое, что пока есть.', mine: false),
  ];

  // «Якорь» — сообщение, которое было верхним до подгрузки.
  // По его позиции на экране мы компенсируем сдвиг контента.
  String _anchorId = 'm1';
  final _anchorKey = GlobalKey();
  double? _dyBefore;

  void _loadOlder() {
    // 1. Замер ДО вставки: где верхнее сообщение сейчас на экране
    final rb = _anchorKey.currentContext?.findRenderObject() as RenderBox?;
    if (rb != null && rb.attached) {
      _dyBefore = rb.localToGlobal(Offset.zero).dy;
    }

    // 2. Вставляем страницу истории в начало
    _counter++;
    final older = List.generate(3, (i) => Message(
      id: 'old$_counter-$i',
      text: 'Страница $_counter: старое сообщение №${_counter * 3 - i}',
      mine: i.isOdd,
    ));
    setState(() => messages = [...older, ...messages]);

    // 3. После кадра возвращаем якорное сообщение на прежнее место экрана
    WidgetsBinding.instance.addPostFrameCallback((_) {
      final rb2 = _anchorKey.currentContext?.findRenderObject() as RenderBox?;
      if (rb2 == null || !rb2.attached || _dyBefore == null) return;
      final dyAfter = rb2.localToGlobal(Offset.zero).dy;
      final pos = _scroll.position;
      final target = (_scroll.offset + (dyAfter - _dyBefore!))
          .clamp(0.0, pos.maxScrollExtent)
          .toDouble();
      _scroll.jumpTo(target);

      // Фокус ввода после перестройки дерева
      _focus.requestFocus();

      // Якорем на следующий раз станет новое верхнее сообщение
      setState(() => _anchorId = messages.first.id);
    });
  }

  void _send() {
    if (_input.text.trim().isEmpty) return;
    setState(() {
      messages.add(Message(
        id: 'new${DateTime.now().millisecondsSinceEpoch}',
        text: _input.text.trim(),
        mine: true,
      ));
      _input.clear();
    });
    WidgetsBinding.instance.addPostFrameCallback((_) {
      _focus.requestFocus();
      if (_scroll.hasClients) {
        _scroll.jumpTo(_scroll.position.maxScrollExtent);
      }
    });
  }

  @override
  void dispose() {
    _scroll.dispose();
    _focus.dispose();
    _input.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Чат'),
        actions: [
          IconButton(
            icon: const Icon(Icons.history),
            tooltip: 'Подгрузить историю вверх',
            onPressed: _loadOlder,
          ),
        ],
      ),
      body: Column(
        children: [
          Expanded(
            child: ListView.builder(
              controller: _scroll,
              padding: const EdgeInsets.symmetric(vertical: 8),
              itemCount: messages.length,
              // ГЛАВНОЕ: сопоставление элементов по id при сдвиге индексов.
              // Благодаря этому SelectableText не пересоздаётся,
              // и выделение текста не сбрасывается
              findChildIndexCallback: (key) {
                if (key is! ValueKey<String>) return null; // якорь — GlobalKey
                final i = messages.indexWhere((m) => m.id == key.value);
                return i == -1 ? null : i;
              },
              itemBuilder: (context, index) {
                final m = messages[index];
                return MessageTile(
                  key: m.id == _anchorId ? _anchorKey : ValueKey(m.id),
                  message: m,
                );
              },
            ),
          ),
          SafeArea(
            top: false,
            child: Padding(
              padding: const EdgeInsets.fromLTRB(8, 4, 8, 8),
              child: Row(
                children: [
                  Expanded(
                    child: TextField(
                      controller: _input,
                      focusNode: _focus, // ← один узел на всё время жизни экрана
                      decoration: const InputDecoration(
                        hintText: 'Сообщение...',
                        border: OutlineInputBorder(),
                        isDense: true,
                      ),
                      onSubmitted: (_) => _send(),
                    ),
                  ),
                  const SizedBox(width: 8),
                  IconButton(
                    icon: const Icon(Icons.send, color: Colors.indigo),
                    onPressed: _send,
                  ),
                ],
              ),
            ),
          ),
        ],
      ),
    );
  }
}

class Message {
  final String id;
  final String text;
  final bool mine;
  const Message({required this.id, required this.text, required this.mine});
}

class MessageTile extends StatelessWidget {
  final Message message;
  const MessageTile({super.key, required this.message});

  @override
  Widget build(BuildContext context) {
    final mine = message.mine;
    return Align(
      alignment: mine ? Alignment.centerRight : Alignment.centerLeft,
      child: Container(
        margin: const EdgeInsets.symmetric(horizontal: 12, vertical: 4),
        padding: const EdgeInsets.symmetric(horizontal: 14, vertical: 10),
        constraints: const BoxConstraints(maxWidth: 300),
        decoration: BoxDecoration(
          color: mine ? Colors.indigo.shade100 : Colors.grey.shade200,
          borderRadius: BorderRadius.circular(14), // ← теперь легально
        ),
        child: SelectableText(
          message.text, // ← настоящий выделяемый текст
          style: const TextStyle(fontSize: 15),
        ),
      ),
    );
  }
}
```
### Блок 3: GlobalKey, формы и вычисление геометрии (21–30)

21. **Интерактивный туториал (Spotlight Onboarding):** Найдите абсолютные экранные координаты кнопки «Добавить в корзину» и подсветите её затемняющим оверлеем.

<img width="330" height="716" alt="image" src="https://github.com/user-attachments/assets/d345d312-b543-4883-b989-0a775d34a158" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});
  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: ShopScreen(),
    debugShowCheckedModeBanner: false,
  );
}

class ShopScreen extends StatefulWidget {
  const ShopScreen({super.key});
  @override
  State<ShopScreen> createState() => _ShopScreenState();
}

class _ShopScreenState extends State<ShopScreen> {
  // Ключ на цели туториала — через него достанем экранные координаты
  final cartKey = GlobalKey();

  // Прямоугольник кнопки в координатах экрана
  Rect? _spotRect;

  @override
  void initState() {
    super.initState();
    // Координаты имеют смысл только после первого кадра,
    // когда кнопка реально разложена на экране
    WidgetsBinding.instance.addPostFrameCallback((_) => _capture());
  }

  void _capture() {
    final ctx = cartKey.currentContext;
    if (ctx == null) return;
    final box = ctx.findRenderObject() as RenderBox;
    if (!box.attached) return;
    final rect = box.localToGlobal(Offset.zero) & box.size; // ← абсолютные координаты
    setState(() => _spotRect = rect);
  }

  void _finish() {
    setState(() => _spotRect = null);
    ScaffoldMessenger.of(context).showSnackBar(
      const SnackBar(content: Text('Туториал завершён!')),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Магазин')),
      body: Stack(
        children: [
          // Контент страницы
          ListView.builder(
            padding: const EdgeInsets.only(top: 8, bottom: 100),
            itemCount: 20,
            itemBuilder: (context, i) => ListTile(
              leading: const CircleAvatar(child: Icon(Icons.inventory_2)),
              title: Text('Товар №${i + 1}'),
              subtitle: const Text('1 990 ₽'),
              trailing: i == 2
                  // Цель подсветки — одна из кнопок в списке
                  ? ElevatedButton.icon(
                      key: cartKey,
                      onPressed: () {},
                      icon: const Icon(Icons.add_shopping_cart, size: 18),
                      label: const Text('В корзину'),
                    )
                  : null,
            ),
          ),

          // Затемняющий оверлей с «дыркой» — рисуется только когда есть цель
          if (_spotRect != null) ...[
            IgnorePointer(
              ignoring: false,
              child: GestureDetector(
                onTap: _finish, // тап по затемнению — пропустить
                child: CustomPaint(
                  size: MediaQuery.of(context).size,
                  painter: SpotlightPainter(_spotRect!),
                ),
              ),
            ),
            // Подсказка позиционируется ПОД кнопкой (или над ней, если мало места)
            _HintBubble(rect: _spotRect!, onDismiss: _finish),
          ],

          // Кнопка повторного запуска — поверх оверлея не нужна,
          // туториал перезапускается из SnackBar через действие ниже
        ],
      ),
    );
  }
}

class SpotlightPainter extends CustomPainter {
  final Rect hole;

  SpotlightPainter(this.hole);

  @override
  void paint(Canvas canvas, Size size) {
    final full = Offset.zero & size;
    final dim = Paint()..color = Colors.black54;

    // saveLayer позволяет «стереть» часть нарисованного затемнения
    canvas.saveLayer(full, dim);
    canvas.drawRect(full, dim);

    final rrect = RRect.fromRectAndRadius(
      hole.inflate(8), // отступ вокруг кнопки
      const Radius.circular(12),
    );
    canvas.drawRRect(rrect, Paint()..blendMode = BlendMode.clear);
    canvas.restore();
  }

  @override
  bool shouldRepaint(covariant SpotlightPainter oldDelegate) =>
      oldDelegate.hole != hole;
}

class _HintBubble extends StatelessWidget {
  final Rect rect;
  final VoidCallback onDismiss;

  const _HintBubble({required this.rect, required this.onDismiss});

  @override
  Widget build(BuildContext context) {
    // Ставим пузырь над кнопкой, если снизу мало места, иначе — под ней
    final screenH = MediaQuery.of(context).size.height;
    final below = rect.bottom + 90 < screenH;
    final top = below ? rect.bottom + 16 : null;
    final bottom = below ? null : screenH - rect.top + 16;

    return Positioned(
      top: top,
      bottom: bottom,
      left: 24,
      right: 24,
      child: Container(
        padding: const EdgeInsets.all(16),
        decoration: BoxDecoration(
          color: Colors.indigo,
          borderRadius: BorderRadius.circular(12),
        ),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            const Text(
              'Это кнопка «В корзину»',
              style: TextStyle(
                color: Colors.white,
                fontSize: 16,
                fontWeight: FontWeight.bold,
              ),
            ),
            const SizedBox(height: 6),
            const Text(
              'Нажмите её, чтобы добавить товар. '
              'Тап по затемнённой области завершит подсказку.',
              style: TextStyle(color: Colors.white70, fontSize: 13),
            ),
            Align(
              alignment: Alignment.centerRight,
              child: TextButton(
                onPressed: onDismiss,
                child: const Text('Понятно', style: TextStyle(color: Colors.white)),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```
22. **Валидация многостраничной анкеты:** Свяжите три независимых шага анкеты с единым `GlobalKey<FormState>` для сквозной валидации перед отправкой.

<img width="331" height="717" alt="image" src="https://github.com/user-attachments/assets/e9ed1707-d630-4a6b-a882-3aea80bb57da" />
<img width="330" height="720" alt="image" src="https://github.com/user-attachments/assets/3c5b731f-8489-49e8-954b-7fa35204e6c1" />
<img width="331" height="720" alt="image" src="https://github.com/user-attachments/assets/47095217-7431-4c6a-9461-03cbf25243fb" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});
  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: QuestionnaireScreen(),
    debugShowCheckedModeBanner: false,
  );
}

class QuestionnaireScreen extends StatefulWidget {
  const QuestionnaireScreen({super.key});
  @override
  State<QuestionnaireScreen> createState() => _QuestionnaireScreenState();
}

class _QuestionnaireScreenState extends State<QuestionnaireScreen> {
  // ЕДИНСТВЕННЫЙ ключ на все три шага:
  // Form оборачивает IndexedStack, где шаги живут одновременно
  final _formKey = GlobalKey<FormState>();

  int _step = 0;
  bool _consent = false;
  bool _sent = false;

  // Валидаторы при каждом проходе validate() помечают свой шаг,
  // если он не прошёл проверку
  final _failedSteps = <int>{};

  // Фабрика валидаторов: оборачивает правило и запоминает шаг при ошибке
  String? Function(String?) _fieldValidator({
    required int step,
    required String? Function(String?) rule,
  }) {
    return (value) {
      final error = rule(value);
      if (error != null) _failedSteps.add(step);
      return error;
    };
  }

  void _submit() {
    _failedSteps.clear(); // чистим метки прошлого прохода
    FocusScope.of(context).unfocus();

    final ok = _formKey.currentState!.validate(); // ← проверяет ВСЕ шаги разом

    if (!ok) {
      final firstBad = _failedSteps.reduce((a, b) => a < b ? a : b);
      setState(() => _step = firstBad); // показываем первый шаг с ошибкой
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(
          content: Text('Проверьте шаг ${firstBad + 1} — там есть ошибки'),
        ),
      );
      return;
    }

    setState(() => _sent = true);
    ScaffoldMessenger.of(context).showSnackBar(
      const SnackBar(content: Text('Анкета отправлена!')),
    );
  }

  @override
  Widget build(BuildContext context) {
    if (_sent) {
      return Scaffold(
        appBar: AppBar(title: const Text('Анкета')),
        body: const Center(child: Text('Готово! Анкета отправлена ✅')),
      );
    }

    return Scaffold(
      appBar: AppBar(
        title: Text('Анкета — шаг ${_step + 1} из 3'),
        bottom: PreferredSize(
          preferredSize: const Size.fromHeight(4),
          child: LinearProgressIndicator(
            value: (_step + 1) / 3,
            minHeight: 4,
          ),
        ),
      ),
      body: Form(
        key: _formKey, // один ключ на всё
        child: Column(
          children: [
            Expanded(
              // IndexedStack держит ВСЕ шаги в дереве:
              // невидимые шаги сохраняют введённый текст и участвуют в validate()
              child: IndexedStack(
                index: _step,
                children: [
                  _buildStep1(),
                  _buildStep2(),
                  _buildStep3(),
                ],
              ),
            ),
            SafeArea(
              top: false,
              child: Padding(
                padding: const EdgeInsets.all(12),
                child: Row(
                  children: [
                    if (_step > 0)
                      TextButton(
                        onPressed: () => setState(() => _step--),
                        child: const Text('Назад'),
                      ),
                    const Spacer(),
                    if (_step < 2)
                      FilledButton(
                        onPressed: () => setState(() => _step++),
                        child: const Text('Далее'),
                      )
                    else
                      FilledButton(
                        onPressed: _submit,
                        child: const Text('Отправить'),
                      ),
                  ],
                ),
              ),
            ),
          ],
        ),
      ),
    );
  }

  Widget _buildStep1() {
    return ListView(
      padding: const EdgeInsets.all(16),
      children: [
        Text('Контакты', style: Theme.of(context).textTheme.titleLarge),
        const SizedBox(height: 16),
        TextFormField(
          decoration: const InputDecoration(
            labelText: 'Имя',
            border: OutlineInputBorder(),
          ),
          validator: _fieldValidator(
            step: 0,
            rule: (v) => (v == null || v.trim().isEmpty) ? 'Введите имя' : null,
          ),
        ),
        const SizedBox(height: 12),
        TextFormField(
          decoration: const InputDecoration(
            labelText: 'Email',
            border: OutlineInputBorder(),
          ),
          keyboardType: TextInputType.emailAddress,
          validator: _fieldValidator(
            step: 0,
            rule: (v) =>
                (v == null || !v.contains('@')) ? 'Введите корректный email' : null,
          ),
        ),
      ],
    );
  }

  Widget _buildStep2() {
    return ListView(
      padding: const EdgeInsets.all(16),
      children: [
        Text('Адрес доставки', style: Theme.of(context).textTheme.titleLarge),
        const SizedBox(height: 16),
        TextFormField(
          decoration: const InputDecoration(
            labelText: 'Телефон',
            border: OutlineInputBorder(),
          ),
          keyboardType: TextInputType.phone,
          validator: _fieldValidator(
            step: 1,
            rule: (v) {
              final digits = v?.replaceAll(RegExp(r'\D'), '') ?? '';
              return digits.length < 10 ? 'Введите не менее 10 цифр' : null;
            },
          ),
        ),
        const SizedBox(height: 12),
        TextFormField(
          decoration: const InputDecoration(
            labelText: 'Город, улица, дом',
            border: OutlineInputBorder(),
          ),
          validator: _fieldValidator(
            step: 1,
            rule: (v) => (v == null || v.trim().isEmpty) ? 'Введите адрес' : null,
          ),
        ),
      ],
    );
  }

  Widget _buildStep3() {
    return ListView(
      padding: const EdgeInsets.all(16),
      children: [
        Text('Подтверждение', style: Theme.of(context).textTheme.titleLarge),
        const SizedBox(height: 16),
        // Произвольное поле: обычный validator у чекбокса не бывает,
        // поэтому оборачиваем его в FormField<bool> — он попадает
        // под тот же единый FormState
        FormField<bool>(
          initialValue: _consent,
          validator: (v) {
            if (v == null || !v) {
              _failedSteps.add(2);
              return 'Нужно согласие на обработку данных';
            }
            return null;
          },
          builder: (state) => Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              CheckboxListTile(
                value: _consent,
                controlAffinity: ListTileControlAffinity.leading,
                title: const Text('Согласен с условиями и обработкой данных'),
                onChanged: (v) {
                  setState(() => _consent = v ?? false);
                  state.didChange(v); // сообщаем FormField об изменении
                },
              ),
              if (state.hasError)
                Padding(
                  padding: const EdgeInsets.only(left: 8),
                  child: Text(
                    state.errorText!,
                    style: TextStyle(color: Theme.of(context).colorScheme.error, fontSize: 12),
                  ),
                ),
            ],
          ),
        ),
      ],
    );
  }
}
```
23. **Программная прокрутка к полю с ошибкой:** При неудачной валидации формы автоматически вычислите координаты первого невалидного поля и выполните `Scrollable.ensureVisible()`.

<img width="329" height="718" alt="image" src="https://github.com/user-attachments/assets/2fafe538-ad05-46d1-b548-4eb31565835f" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});
  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: QuestionnaireScreen(),
    debugShowCheckedModeBanner: false,
  );
}

class QuestionnaireScreen extends StatefulWidget {
  const QuestionnaireScreen({super.key});
  @override
  State<QuestionnaireScreen> createState() => _QuestionnaireScreenState();
}

class _QuestionnaireScreenState extends State<QuestionnaireScreen> {
  final _formKey = GlobalKey<FormState>();

  // Ключ на КАЖДОЕ поле — через них будем прокручивать к первому ошибочному
  final _nameKey = GlobalKey<FormFieldState<String>>();
  final _emailKey = GlobalKey<FormFieldState<String>>();
  final _phoneKey = GlobalKey<FormFieldState<String>>();
  final _addressKey = GlobalKey<FormFieldState<String>>();
  final _commentKey = GlobalKey<FormFieldState<String>>();

  // Сбор ошибок: порядок полей — как на экране (сверху вниз)
  final _fieldsInOrder = <GlobalKey<FormFieldState<String>>>[];

  @override
  void initState() {
    super.initState();
    _fieldsInOrder.addAll([_nameKey, _emailKey, _phoneKey, _addressKey, _commentKey]);
  }

  void _submit() {
    FocusScope.of(context).unfocus();
    if (!_formKey.currentState!.validate()) {
      // После validate() hasError уже выставлен у всех полей.
      // Ищем ПЕРВОЕ по визуальному порядку поле с ошибкой
      final firstBad = _fieldsInOrder.firstWhere(
        (k) => k.currentState?.hasError ?? false,
        orElse: () => _fieldsInOrder.first,
      );

      // ensureVisible вызываем после кадра: состояние ошибки
      // уже перерисовало поля (раскрылись errorText), высоты изменились
      WidgetsBinding.instance.addPostFrameCallback((_) => _reveal(firstBad));
      return;
    }

    ScaffoldMessenger.of(context).showSnackBar(
      const SnackBar(content: Text('Анкета отправлена!')),
    );
  }

  void _reveal(GlobalKey<FormFieldState<String>> fieldKey) {
    final ctx = fieldKey.currentContext;
    if (ctx == null) return;
    Scrollable.ensureVisible(
      ctx,
      duration: const Duration(milliseconds: 400),
      curve: Curves.easeOutCubic,
      alignment: 0.3, // поле окажется на 30% высоты вьюпорта — видно и поле, и errorText под ним
      // alignment если поле уже видно — прокрутки не будет, это нормальное поведение
    );
  }

  String? _required(String? v) => (v == null || v.trim().isEmpty) ? 'Обязательное поле' : null;

  String? _email(String? v) {
    if (v == null || v.trim().isEmpty) return 'Обязательное поле';
    return RegExp(r'^[^@\s]+@[^@\s]+\.[^@\s]+$').hasMatch(v)
        ? null
        : 'Некорректный email';
  }

  String? _phone(String? v) {
    final digits = v?.replaceAll(RegExp(r'\D'), '') ?? '';
    return digits.length >= 10 ? null : 'Не менее 10 цифр';
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Анкета')),
      body: Form(
        key: _formKey,
        child: Column(
          children: [
            Expanded(
              child: SingleChildScrollView(
                padding: const EdgeInsets.all(16),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    _section('Контакты'),
                    TextFormField(
                      key: _nameKey,
                      decoration: const InputDecoration(
                        labelText: 'Имя',
                        border: OutlineInputBorder(),
                      ),
                      validator: _required,
                      autovalidateMode: AutovalidateMode.disabled,
                    ),
                    const SizedBox(height: 12),
                    TextFormField(
                      key: _emailKey,
                      decoration: const InputDecoration(
                        labelText: 'Email',
                        border: OutlineInputBorder(),
                      ),
                      keyboardType: TextInputType.emailAddress,
                      validator: _email,
                    ),

                    _section('Доставка'),
                    TextFormField(
                      key: _phoneKey,
                      decoration: const InputDecoration(
                        labelText: 'Телефон',
                        border: OutlineInputBorder(),
                      ),
                      keyboardType: TextInputType.phone,
                      validator: _phone,
                    ),
                    const SizedBox(height: 12),
                    TextFormField(
                      key: _addressKey,
                      decoration: const InputDecoration(
                        labelText: 'Город, улица, дом',
                        border: OutlineInputBorder(),
                      ),
                      validator: _required,
                    ),
                    const SizedBox(height: 12),
                    TextFormField(
                      key: _commentKey,
                      decoration: const InputDecoration(
                        labelText: 'Комментарий (необязательно)',
                        border: OutlineInputBorder(),
                      ),
                      maxLines: 3,
                      // Валидатор «разбросан» намеренно: комментарий
                      // не должен попадать в обязательные,
                      // но ключ всё равно в общем списке порядка
                      validator: null,
                    ),

                    const SizedBox(height: 24),
                    SizedBox(
                      width: double.infinity,
                      child: FilledButton(
                        onPressed: _submit,
                        child: const Text('Отправить'),
                      ),
                    ),
                    const SizedBox(height: 40),
                  ],
                ),
              ),
            ),
          ],
        ),
      ),
    );
  }

  Widget _section(String title) => Padding(
    padding: const EdgeInsets.only(top: 8, bottom: 12),
    child: Text(title, style: Theme.of(context).textTheme.titleMedium),
  );
}
```
24. **Контекстное меню над элементом по тапу:** Определите позицию карточки на экране и откройте кастомное меню `showMenu` точно под ней.

<img width="332" height="720" alt="image" src="https://github.com/user-attachments/assets/f522f172-826c-4e28-a04b-34eadbf1438a" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});
  @override
  Widget build(BuildContext context) => const MaterialApp(
    home: CardsScreen(),
    debugShowCheckedModeBanner: false,
  );
}

class CardsScreen extends StatefulWidget {
  const CardsScreen({super.key});
  @override
  State<CardsScreen> createState() => _CardsScreenState();
}

class _CardsScreenState extends State<CardsScreen> {
  static const _cardCount = 12;

  // Свой ключ на каждую карточку — измеряем именно её RenderBox
  late final List<GlobalKey> _cardKeys =
      List.generate(_cardCount, (_) => GlobalKey());

  List<PopupMenuEntry<String>> get _menuItems => const [
    PopupMenuItem(value: 'rename', height: 48, child: ListTile(
      leading: Icon(Icons.edit_outlined),
      title: Text('Переименовать'),
      dense: true,
      contentPadding: EdgeInsets.zero,
    )),
    PopupMenuItem(value: 'duplicate', height: 48, child: ListTile(
      leading: Icon(Icons.copy_outlined),
      title: Text('Дублировать'),
      dense: true,
      contentPadding: EdgeInsets.zero,
    )),
    PopupMenuDivider(),
    PopupMenuItem(value: 'delete', height: 48, child: ListTile(
      leading: Icon(Icons.delete_outline, color: Colors.red),
      title: Text('Удалить', style: TextStyle(color: Colors.red)),
      dense: true,
      contentPadding: EdgeInsets.zero,
    )),
  ];

  Future<void> _openMenu(int index, String title) async {
    // 1. Прямоугольник карточки в координатах экрана
    final cardCtx = _cardKeys[index].currentContext;
    if (cardCtx == null) return;
    final cardBox = cardCtx.findRenderObject()! as RenderBox;
    final cardRect = cardBox.localToGlobal(Offset.zero) & cardBox.size;

    // 2. Система координат Overlay — именно в нём showMenu разместит меню
    final overlay = Overlay.of(context).context.findRenderObject()! as RenderBox;
    final overlayRect = overlay.localToGlobal(Offset.zero) & overlay.size;

    // 3. Полоса прямо под нижним краем карточки — тот же приём,
    //    что использует PopupMenuButton внутри себя
    final position = RelativeRect.fromLTRB(
      cardRect.left,
      cardRect.bottom,
      overlayRect.width - cardRect.right,
      overlayRect.height - cardRect.bottom,
    );

    final picked = await showMenu<String>(
      context: context,
      position: position,
      items: _menuItems,
      elevation: 8,
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
    );

    if (!mounted || picked == null) return;
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(content: Text('"$title" → действие "$picked"')),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Мои карточки')),
      body: ListView.builder(
        padding: const EdgeInsets.all(12),
        itemCount: _cardCount,
        itemBuilder: (context, index) {
          final title = 'Проект №${index + 1}';
          return _Card(
            key: _cardKeys[index], // ← ключ на саму карточку
            title: title,
            onTap: () => _openMenu(index, title), // тап — как в задаче
            onLongPress: () => _openMenu(index, title), // long-press как бонус
          );
        },
      ),
    );
  }
}

class _Card extends StatelessWidget {
  final String title;
  final VoidCallback onTap;
  final VoidCallback onLongPress;

  const _Card({
    super.key,
    required this.title,
    required this.onTap,
    required this.onLongPress,
  });

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: onTap,
      onLongPress: onLongPress,
      child: Card(
        child: ListTile(
          leading: const CircleAvatar(child: Icon(Icons.folder_outlined)),
          title: Text(title),
          subtitle: const Text('Нажмите, чтобы открыть меню'),
          trailing: const Icon(Icons.more_vert),
        ),
      ),
    );
  }
}
```
25. **Экспорт визитки в графический файл:** Оберните визитную карточку в `RepaintBoundary` с `GlobalKey` и сохраните её в файл PNG.

<img width="332" height="722" alt="image" src="https://github.com/user-attachments/assets/b2b2d030-afa9-4bad-b6dc-883ef91f2ca6" />

```dart
import 'dart:typed_data';
import 'dart:ui' as ui;

import 'package:flutter/material.dart';
import 'package:flutter/rendering.dart';

void main() => runApp(const CardApp());

class CardApp extends StatelessWidget {
  const CardApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      title: 'Экспорт визитки',
      home: BusinessCardScreen(),
    );
  }
}

class BusinessCardScreen extends StatefulWidget {
  const BusinessCardScreen({super.key});

  @override
  State<BusinessCardScreen> createState() => _BusinessCardScreenState();
}

class _BusinessCardScreenState extends State<BusinessCardScreen> {
  final GlobalKey _boundaryKey = GlobalKey();
  Uint8List? _pngBytes;
  bool _isExporting = false;

  Future<void> _exportCard() async {
    setState(() => _isExporting = true);
    try {
      final boundary = _boundaryKey.currentContext?.findRenderObject()
          as RenderRepaintBoundary?;
      if (boundary == null) return;

      final image = await boundary.toImage(pixelRatio: 3.0);
      final byteData = await image.toByteData(format: ui.ImageByteFormat.png);
      setState(() {
        _pngBytes = byteData?.buffer.asUint8List();
      });
    } finally {
      setState(() => _isExporting = false);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Экспорт визитки в PNG')),
      body: SingleChildScrollView(
        padding: const EdgeInsets.all(16),
        child: Column(
          children: [
            RepaintBoundary(
              key: _boundaryKey,
              child: _buildCard(context),
            ),
            const SizedBox(height: 24),
            ElevatedButton.icon(
              icon: const Icon(Icons.image),
              label: const Text('Сделать снимок карточки'),
              onPressed: _isExporting ? null : _exportCard,
            ),
            const SizedBox(height: 24),
            if (_pngBytes != null) ...[
              const Text(
                'PNG, полученный из RepaintBoundary:',
                style: TextStyle(fontWeight: FontWeight.bold),
              ),
              const SizedBox(height: 8),
              Container(
                decoration: BoxDecoration(
                  border: Border.all(color: Colors.grey),
                  borderRadius: BorderRadius.circular(8),
                ),
                child: Image.memory(_pngBytes!),
              ),
              const SizedBox(height: 8),
              Text(
                'Размер PNG: ${_pngBytes!.lengthInBytes ~/ 1024} КБ',
                style: const TextStyle(color: Colors.grey),
              ),
            ],
          ],
        ),
      ),
    );
  }

  Widget _buildCard(BuildContext context) {
    return Container(
      width: 340,
      padding: const EdgeInsets.all(24),
      decoration: BoxDecoration(
        gradient: const LinearGradient(
          colors: [Color(0xFF1E3C72), Color(0xFF2A5298)],
          begin: Alignment.topLeft,
          end: Alignment.bottomRight,
        ),
        borderRadius: BorderRadius.circular(16),
        boxShadow: const [
          BoxShadow(
            color: Colors.black26,
            blurRadius: 12,
            offset: Offset(0, 6),
          ),
        ],
      ),
      child: const Column(
        mainAxisSize: MainAxisSize.min,
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Row(
            children: [
              CircleAvatar(
                radius: 28,
                backgroundColor: Colors.white24,
                child: Icon(Icons.person, size: 32, color: Colors.white),
              ),
              SizedBox(width: 16),
              Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(
                    'Иван Иванов',
                    style: TextStyle(
                      color: Colors.white,
                      fontSize: 22,
                      fontWeight: FontWeight.bold,
                    ),
                  ),
                  Text(
                    'Flutter-разработчик',
                    style: TextStyle(color: Colors.white70, fontSize: 14),
                  ),
                ],
              ),
            ],
          ),
          SizedBox(height: 20),
          Row(
            children: [
              Icon(Icons.phone, color: Colors.white70, size: 18),
              SizedBox(width: 8),
              Text('+7 (900) 123-45-67',
                  style: TextStyle(color: Colors.white, fontSize: 14)),
            ],
          ),
          SizedBox(height: 8),
          Row(
            children: [
              Icon(Icons.email, color: Colors.white70, size: 18),
              SizedBox(width: 8),
              Text('ivan@example.com',
                  style: TextStyle(color: Colors.white, fontSize: 14)),
            ],
          ),
        ],
      ),
    );
  }
}
```
26. **Программное открытие бокового меню (ScaffoldState):** Создайте `GlobalKey<ScaffoldState>()` и откройте `Drawer` из внешнего сервиса.

<img width="331" height="719" alt="image" src="https://github.com/user-attachments/assets/1e702189-5b37-4d83-81fe-f5a19e69bdda" />

```dart
import 'package:flutter/material.dart';

// ---------- Внешний сервис ----------

/// Синглтон с ключом Scaffold. Любой код приложения может
/// вызвать openMenu() — не зная ни про Scaffold, ни про виджеты.
class MenuService {
  MenuService._();

  static final GlobalKey<ScaffoldState> scaffoldKey =
      GlobalKey<ScaffoldState>();

  static void openMenu() {
    final ScaffoldState? scaffold = scaffoldKey.currentState;
    if (scaffold != null) {
      scaffold.openDrawer();
    }
  }
}

/// Пример «настоящего» внешнего сервиса: логика бизнес-уровня.
/// Он ничего не знает о Flutter-виджетах — только вызывает MenuService.
class AuthService {
  Future<void> onSessionExpired() async {
    // ...логика: инвалидация токена, редирект и т. д.
    MenuService.openMenu(); // открыли меню из бизнес-логики
  }
}

// ---------- Приложение ----------

void main() {
  runApp(App());
}

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: HomeScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class HomeScreen extends StatefulWidget {
  const HomeScreen({Key? key}) : super(key: key);

  @override
  _HomeScreenState createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  final AuthService _auth = AuthService();

  @override
  Widget build(BuildContext context) {
    // Ключ сервиса вешается именно здесь — на Scaffold
    return Scaffold(
      key: MenuService.scaffoldKey,
      appBar: AppBar(title: const Text('Программный Drawer')),
      drawer: Drawer(
        child: ListView(
          padding: EdgeInsets.zero,
          children: <Widget>[
            const DrawerHeader(
              decoration: BoxDecoration(color: Color(0xFF1A237E)),
              child: Text(
                'Меню',
                style: TextStyle(color: Colors.white, fontSize: 24),
              ),
            ),
            ListTile(
              leading: const Icon(Icons.home),
              title: const Text('Главная'),
              onTap: () => Navigator.pop(context),
            ),
            ListTile(
              leading: const Icon(Icons.settings),
              title: const Text('Настройки'),
              onTap: () => Navigator.pop(context),
            ),
          ],
        ),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            const Text('Меню открывается тремя способами:'),
            const SizedBox(height: 16),
            ElevatedButton(
              onPressed: MenuService.openMenu,
              child: const Text('Из кнопки через сервис'),
            ),
            const SizedBox(height: 12),
            ElevatedButton(
              onPressed: () => _auth.onSessionExpired(),
              child: const Text('Из внешнего сервиса (AuthService)'),
            ),
            const SizedBox(height: 12),
            ElevatedButton(
              onPressed: () => Scaffold.of(context).openDrawer(),
              child: const Text('Напрямую через Scaffold.of'),
            ),
          ],
        ),
      ),
    );
  }
}
```
27. **Анимация перелета товара в корзину (Fly Animation):** Вычислите начальные координаты товара и конечные координаты иконки корзины в `AppBar` через два `GlobalKey`.

<img width="329" height="714" alt="image" src="https://github.com/user-attachments/assets/b0027665-2ee8-4049-bed2-a5208cf78243" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const FlyApp());

class FlyApp extends StatelessWidget {
  const FlyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      title: 'Анимация в корзину',
      home: ShopScreen(),
    );
  }
}

class ShopScreen extends StatefulWidget {
  const ShopScreen({super.key});

  @override
  State<ShopScreen> createState() => _ShopScreenState();
}

class _ShopScreenState extends State<ShopScreen> {
  final GlobalKey _cartKey = GlobalKey();
  int _cartCount = 0;

  // Ключи для товаров (по одному на товар)
  final Map<String, GlobalKey> _productKeys = {
    'Кроссовки': GlobalKey(),
    'Кепка': GlobalKey(),
    'Рюкзак': GlobalKey(),
  };

  Rect? _getRectOf(GlobalKey key) {
    final renderObject = key.currentContext?.findRenderObject();
    if (renderObject is! RenderBox || !renderObject.attached) return null;
    final offset = renderObject.localToGlobal(Offset.zero);
    return offset & renderObject.size;
  }

  void _flyToCart(String productName) {
    final startRect = _getRectOf(_productKeys[productName]!);
    final endRect = _getRectOf(_cartKey);
    if (startRect == null || endRect == null) return;

    final overlay = Overlay.of(context);
    late OverlayEntry entry;
    entry = OverlayEntry(
      builder: (context) => _FlyingItem(
        startRect: startRect,
        endRect: endRect,
        productName: productName,
        onCompleted: () {
          entry.remove();
          setState(() => _cartCount++);
        },
      ),
    );
    overlay.insert(entry);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Магазин'),
        actions: [
          IconButton(
            key: _cartKey,
            icon: Badge(
              label: Text('$_cartCount'),
              isLabelVisible: _cartCount > 0,
              child: const Icon(Icons.shopping_cart),
            ),
            onPressed: () {},
          ),
        ],
      ),
      body: ListView(
        padding: const EdgeInsets.all(16),
        children: _productKeys.keys
            .map(
              (name) => Card(
                key: _productKeys[name],
                child: ListTile(
                  leading: CircleAvatar(
                    child: Icon(
                      name == 'Кроссовки'
                          ? Icons.directions_run
                          : name == 'Кепка'
                              ? Icons.face
                              : Icons.backpack,
                    ),
                  ),
                  title: Text(name),
                  trailing: ElevatedButton(
                    onPressed: () => _flyToCart(name),
                    child: const Text('В корзину'),
                  ),
                ),
              ),
            )
            .toList(),
      ),
    );
  }
}

class _FlyingItem extends StatefulWidget {
  final Rect startRect;
  final Rect endRect;
  final String productName;
  final VoidCallback onCompleted;

  const _FlyingItem({
    required this.startRect,
    required this.endRect,
    required this.productName,
    required this.onCompleted,
  });

  @override
  State<_FlyingItem> createState() => _FlyingItemState();
}

class _FlyingItemState extends State<_FlyingItem>
    with SingleTickerProviderStateMixin {
  late final AnimationController _controller;
  late final CurvedAnimation _curve;

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(
      vsync: this,
      duration: const Duration(milliseconds: 700),
    )..forward();
    // Кривая с ускорением в начале и замедлением в конце
    _curve = CurvedAnimation(parent: _controller, curve: Curves.easeInOut);
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return AnimatedBuilder(
      animation: _curve,
      builder: (context, child) {
        final t = _curve.value;
        // Интерполяция координат: от товара к корзине
        final left =
            widget.startRect.left * (1 - t) + widget.endRect.left * t;
        final top = widget.startRect.top * (1 - t) + widget.endRect.top * t;
        // Товар уменьшается по мере полёта
        final size = (1 - 0.6 * t);

        return Positioned(
          left: left,
          top: top,
          child: Opacity(
            opacity: 1 - t * 0.3,
            child: Transform.scale(
              scale: size,
              child: child,
            ),
          ),
        );
      },
      child: Container(
        width: widget.startRect.width,
        height: widget.startRect.height,
        alignment: Alignment.center,
        decoration: BoxDecoration(
          color: Colors.deepOrange.withValues(alpha: 0.9),
          borderRadius: BorderRadius.circular(12),
        ),
        child: const Icon(Icons.card_giftcard, color: Colors.white, size: 32),
      ),
    );
  }
}
```
28. **Доступ к контроллеру видеоплеера:** Получите доступ к внутреннему стейту плеера через `GlobalKey<_VideoPlayerState>()` для принудительной паузы.

<img width="329" height="716" alt="image" src="https://github.com/user-attachments/assets/02b54320-7886-41b5-a6ed-d66f42e6bb34" />
<img width="333" height="721" alt="image" src="https://github.com/user-attachments/assets/bc2cc787-0601-4dc9-889b-03daa18abcce" />

```dart
import 'package:flutter/material.dart';

// ---------- Внешний сервис ----------

class PlayerService {
  PlayerService._();

  // Состояние публичное (VideoPlayerScreenState, без подчёркивания),
  // поэтому GlobalKey<T> компилируется
  static final GlobalKey<VideoPlayerScreenState> playerKey =
      GlobalKey<VideoPlayerScreenState>();

  static void forcePause() {
    final VideoPlayerScreenState? screen = playerKey.currentState;
    if (screen == null) return;          // экран ещё не построен
    screen.pause();                      // публичный метод — контроллер не вскрываем
  }
}

// ---------- Приложение ----------

void main() {
  runApp(App());
}

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: VideoPlayerScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class VideoPlayerScreen extends StatefulWidget {
  const VideoPlayerScreen({Key? key}) : super(key: key);

  @override
  VideoPlayerScreenState createState() => VideoPlayerScreenState(); // публичный!
}

/// Состояние объявлено публичным намеренно: именно его тип
/// указывается в GlobalKey<PlayerService.playerKey>.
class VideoPlayerScreenState extends State<VideoPlayerScreen> {
  bool _isPlaying = false;
  int _seconds = 0;

  /// Публичный API для внешнего управления.
  /// Контроллер/таймер остаются приватными — наружу торчит только pause.
  void pause() {
    if (!_isPlaying) return;
    setState(() {
      _isPlaying = false;
    });
  }

  void _toggle() {
    setState(() => _isPlaying = !_isPlaying);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Плеер')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            Container(
              width: 320,
              height: 180,
              color: Colors.black,
              alignment: Alignment.center,
              child: Text(
                _isPlaying ? '▶ Играет… ($_seconds c)' : '⏸ Пауза',
                style: const TextStyle(color: Colors.white, fontSize: 18),
              ),
            ),
            const SizedBox(height: 16),
            ElevatedButton(
              onPressed: _toggle,
              child: Text(_isPlaying ? 'Пауза' : 'Играть'),
            ),
          ],
        ),
      ),
    );
  }
}

/// Пример внешнего «постановщика паузы»: экран настроек, таймер,
/// обработчик звонка — что угодно вне дерева виджетов.
class SettingsService {
  static void onIncomingCall() {
    PlayerService.forcePause();
  }
}
```
29. **Динамический тултип с указателем:** Нарисуйте треугольный указатель подсказки, направленный строго в центр целевой кнопки.

<img width="331" height="717" alt="image" src="https://github.com/user-attachments/assets/9370e619-890d-459d-956c-8daff695dace" />

```dart
import 'package:flutter/material.dart';

// Константы на верхнем уровне: видны обоим классам
// и остаются константами времени компиляции
const double _bubbleWidth = 240;
const double _arrowW = 16;
const double _arrowH = 9;
const double _gap = 6;

void main() {
  runApp(App());
}

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: TooltipDemo(),
      debugShowCheckedModeBanner: false,
    );
  }
}

/// Готовая спецификация бабла: координаты посчитаны,
/// остаётся только отрисовать.
class _BubbleSpec {
  final String text;
  final double left;
  final double top; // используется при показе снизу
  final double bottom; // используется при показе сверху
  final double arrowDx;
  final bool arrowUp;

  const _BubbleSpec({
    required this.text,
    required this.left,
    required this.top,
    required this.bottom,
    required this.arrowDx,
    required this.arrowUp,
  });
}

class TooltipDemo extends StatefulWidget {
  const TooltipDemo({Key? key}) : super(key: key);

  @override
  _TooltipDemoState createState() => _TooltipDemoState();
}

class _TooltipDemoState extends State<TooltipDemo> {
  final GlobalKey _btnTop = GlobalKey();
  final GlobalKey _btnMid = GlobalKey();
  final GlobalKey _btnBottom = GlobalKey();

  OverlayEntry? _entry;
  final ValueNotifier<_BubbleSpec?> _spec =
      ValueNotifier<_BubbleSpec?>(null);

  void _show(GlobalKey targetKey, String text) {
    _hide();

    final OverlayState overlay = Overlay.of(context);

    final OverlayEntry entry = OverlayEntry(
      builder: (_) => ValueListenableBuilder<_BubbleSpec?>(
        valueListenable: _spec,
        builder: (BuildContext _, _BubbleSpec? spec, Widget? __) {
          if (spec == null) return const SizedBox.shrink();
          return Stack(
            children: <Widget>[
              Positioned.fill(
                child: GestureDetector(
                  onTap: _hide,
                  child: Container(color: Colors.black26),
                ),
              ),
              Positioned(
                left: spec.left,
                top: spec.arrowUp ? null : spec.top,
                bottom: spec.arrowUp ? spec.bottom : null,
                child: _TooltipBubble(
                  text: spec.text,
                  arrowDx: spec.arrowDx,
                  arrowUp: spec.arrowUp,
                ),
              ),
            ],
          );
        },
      ),
    );

    overlay.insert(entry);
    _entry = entry;

    WidgetsBinding.instance.addPostFrameCallback((_) {
      if (!mounted) return;

      final BuildContext? ctx = targetKey.currentContext;
      if (ctx == null) {
        _hide();
        return;
      }

      final RenderBox btn = ctx.findRenderObject() as RenderBox;
      final RenderBox overlayBox =
          overlay.context.findRenderObject() as RenderBox;

      final Rect r =
          btn.localToGlobal(Offset.zero, ancestor: overlayBox) & btn.size;
      final Offset center = btn.localToGlobal(
          btn.size.center(Offset.zero), ancestor: overlayBox);
      final Size os = overlayBox.size;

      final bool showAbove = r.top > 90;

      double left = center.dx - _bubbleWidth / 2;
      left = left.clamp(8.0, os.width - _bubbleWidth - 8.0).toDouble();

      double dx = center.dx - left - _arrowW / 2;
      dx = dx.clamp(12.0, _bubbleWidth - _arrowW - 12.0).toDouble();

      _spec.value = _BubbleSpec(
        text: text,
        left: left,
        top: r.bottom + _gap,
        bottom: os.height - r.top + _gap,
        arrowDx: dx,
        arrowUp: !showAbove,
      );
    });
  }

  void _hide() {
    _spec.value = null;
    _entry?.remove();
    _entry = null;
  }

  @override
  void dispose() {
    _entry?.remove();
    _entry = null;
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Тултип с указателем')),
      body: Column(
        children: <Widget>[
          Padding(
            padding: const EdgeInsets.only(top: 8),
            child: ElevatedButton(
              key: _btnTop,
              onPressed: () => _show(_btnTop,
                  'Эта подсказка раскрылась снизу — сверху не хватило места'),
              child: const Text('Купить'),
            ),
          ),
          const Spacer(),
          ElevatedButton(
            key: _btnMid,
            onPressed: () => _show(
                _btnMid, 'Обычный тултип: остриё смотрит точно в центр кнопки'),
            child: const Text('Поделиться'),
          ),
          const Spacer(),
          Padding(
            padding: const EdgeInsets.only(bottom: 24),
            child: ElevatedButton(
              key: _btnBottom,
              onPressed: () =>
                  _show(_btnBottom, 'А эта — сверху, место хватило'),
              child: const Text('В избранное'),
            ),
          ),
        ],
      ),
    );
  }
}

class _TooltipBubble extends StatelessWidget {
  final String text;
  final double arrowDx;
  final bool arrowUp;

  const _TooltipBubble({
    Key? key,
    required this.text,
    required this.arrowDx,
    required this.arrowUp,
  }) : super(key: key);

  static const Color _color = Color(0xFF1A237E);

  @override
  Widget build(BuildContext context) {
    return Stack(
      children: <Widget>[
        Padding(
          padding: EdgeInsets.only(
            top: arrowUp ? _arrowH : 0.0,
            bottom: arrowUp ? 0.0 : _arrowH,
          ),
          child: Container(
            width: _bubbleWidth,
            padding: const EdgeInsets.symmetric(horizontal: 14, vertical: 10),
            decoration: BoxDecoration(
              color: _color,
              borderRadius: BorderRadius.circular(8),
            ),
            child: Text(
              text,
              style: const TextStyle(
                color: Colors.white,
                fontSize: 14,
                height: 1.3,
              ),
            ),
          ),
        ),
        Positioned(
          left: arrowDx,
          top: arrowUp ? 0.0 : null,
          bottom: arrowUp ? null : 0.0,
          child: CustomPaint(
            size: const Size(_arrowW, _arrowH),
            painter: _ArrowPainter(_color, arrowUp),
          ),
        ),
      ],
    );
  }
}

class _ArrowPainter extends CustomPainter {
  final Color color;
  final bool up;

  _ArrowPainter(this.color, this.up);

  @override
  void paint(Canvas canvas, Size size) {
    final Path path = Path();
    if (up) {
      path.moveTo(0, size.height);
      path.lineTo(size.width, size.height);
      path.lineTo(size.width / 2, 0);
    } else {
      path.moveTo(0, 0);
      path.lineTo(size.width, 0);
      path.lineTo(size.width / 2, size.height);
    }
    path.close();
    canvas.drawPath(path, Paint()..color = color);
  }

  @override
  bool shouldRepaint(_ArrowPainter oldDelegate) =>
      oldDelegate.color != color || oldDelegate.up != up;
}
```
30. **Замер реальной высоты контента:** Определите фактическую высоту отрендеренного виджета отзыва до его отображения на экране.

<img width="326" height="714" alt="image" src="https://github.com/user-attachments/assets/fcdecc29-c646-4397-8e9d-2efc70860e1a" />

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(App());
}

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: ReviewsScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class ReviewData {
  final String author;
  final String text;
  const ReviewData(this.author, this.text);
}

const List<ReviewData> _reviews = <ReviewData>[
  ReviewData(
    'Марина К.',
    'Отличный сервис! Заказ пришёл раньше срока, упаковка целая, а качество — как на картинках. '
        'Отдельное спасибо курьеру за аккуратность и вежливость: договорился о времени, позвонил заранее. '
        'Обязательно вернусь за покупками снова и порекомендую друзьям — редко встречаешь такую заботу о клиенте.',
  ),
  ReviewData('Игорь П.', 'Короткий отзыв: всё хорошо.'),
];

class ReviewsScreen extends StatelessWidget {
  const ReviewsScreen({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Отзывы')),
      body: ListView.builder(
        padding: const EdgeInsets.all(12),
        itemCount: _reviews.length,
        itemBuilder: (BuildContext context, int index) {
          return ReviewCard(review: _reviews[index]);
        },
      ),
    );
  }
}

class ReviewCard extends StatefulWidget {
  final ReviewData review;
  const ReviewCard({Key? key, required this.review}) : super(key: key);

  @override
  _ReviewCardState createState() => _ReviewCardState();
}

class _ReviewCardState extends State<ReviewCard> {
  final GlobalKey _collapsedKey = GlobalKey();
  final GlobalKey _measureKey = GlobalKey();

  double? _collapsedHeight;
  double? _fullHeight;
  bool _expanded = false;

  @override
  void initState() {
    super.initState();
    // Замер происходит после первого кадра — до того,
    // как пользователь успеет что-либо увидеть
    WidgetsBinding.instance.addPostFrameCallback((_) => _measure());
  }

  void _measure() {
    final BuildContext? collapsedCtx = _collapsedKey.currentContext;
    final BuildContext? fullCtx = _measureKey.currentContext;

    final double? collapsed = collapsedCtx == null
        ? _collapsedHeight
        : (collapsedCtx.findRenderObject() as RenderBox).size.height;
    final double? full = fullCtx == null
        ? null
        : (fullCtx.findRenderObject() as RenderBox).size.height;

    if (!mounted || full == null) return;

    setState(() {
      _collapsedHeight = collapsed;
      _fullHeight = full;
    });
  }

  bool get _needsToggle =>
      _fullHeight != null &&
      _collapsedHeight != null &&
      _fullHeight! > _collapsedHeight! + 1.0;

  @override
  Widget build(BuildContext context) {
    final String text = widget.review.text;

    return Card(
      margin: const EdgeInsets.only(bottom: 12),
      child: Padding(
        padding: const EdgeInsets.all(12),
        child: Stack(
          children: <Widget>[
            // --- Видимая часть карточки ---
            Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: <Widget>[
                Row(
                  children: <Widget>[
                    const CircleAvatar(child: Icon(Icons.person)),
                    const SizedBox(width: 10),
                    Expanded(
                      child: Column(
                        crossAxisAlignment: CrossAxisAlignment.start,
                        children: <Widget>[
                          Text(widget.review.author,
                              style: const TextStyle(
                                  fontWeight: FontWeight.bold)),
                          Row(
                            children: <Widget>[
                              for (int i = 0; i < 5; i++)
                                const Icon(Icons.star,
                                    size: 14, color: Colors.amber),
                            ],
                          ),
                        ],
                      ),
                    ),
                  ],
                ),
                const SizedBox(height: 8),
                AnimatedSize(
                  duration: const Duration(milliseconds: 250),
                  curve: Curves.easeInOut,
                  alignment: Alignment.topCenter,
                  child: _expanded
                      ? Text(text)
                      : Text(
                          text,
                          key: _collapsedKey,
                          maxLines: 3,
                          overflow: TextOverflow.ellipsis,
                        ),
                ),
                const SizedBox(height: 8),
                Text(
                  _fullHeight == null
                      ? 'Измеряем высоту…'
                      : 'Полная высота: ' +
                          _fullHeight!.toStringAsFixed(1) +
                          ' px · свёрнутая: ' +
                          (_collapsedHeight?.toStringAsFixed(1) ?? '?') +
                          ' px',
                  style: const TextStyle(
                      fontSize: 12, color: Colors.black45),
                ),
                if (_needsToggle && !_expanded)
                  TextButton(
                    onPressed: () => setState(() => _expanded = true),
                    child: const Text('Показать полностью'),
                  ),
                if (_expanded)
                  TextButton(
                    onPressed: () => setState(() => _expanded = false),
                    child: const Text('Свернуть'),
                  ),
              ],
            ),
            // --- Скрытый замерщик полного текста ---
            // Positioned не даёт ему занимать место в Stack,
            // а Offstage запрещает рисование и обработку тапов.
            // При этом виджет ПОЛНОЦЕННО участвует в раскладке,
            // поэтому RenderBox.size доступен и точен.
            Positioned(
              left: 0,
              right: 0,
              top: 0,
              child: Offstage(
                child: Text(text, key: _measureKey),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```
### Блок 4: Reparenting, анимации и сложные структуры (31–40)

31. **Плавающее видео «Картинка в картинке» (PiP):** Переместите виджет видеоплеера из центра страницы в правый нижний угол при скролле без прерывания звука через `GlobalKey`.



```dart
import 'dart:async';
import 'package:flutter/material.dart';

void main() {
  runApp(App());
}

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: PipDemo(),
      debugShowCheckedModeBanner: false,
    );
  }
}

/// Плеер. Таймер и флаг воспроизведения живут в State —
/// именно они докажут, что переезд не пересоздал виджет:
/// счётчик секунд продолжает тикать без сброса.
class VideoBox extends StatefulWidget {
  const VideoBox({Key? key}) : super(key: key);

  @override
  _VideoBoxState createState() => _VideoBoxState();
}

class _VideoBoxState extends State<VideoBox> {
  bool _playing = true;
  int _seconds = 0;
  Timer? _timer;

  @override
  void initState() {
    super.initState();
    _timer = Timer.periodic(const Duration(seconds: 1), (_) {
      if (_playing) {
        setState(() => _seconds += 1);
      }
    });
  }

  @override
  void dispose() {
    _timer?.cancel();
    super.dispose();
  }

  String get _time {
    final String m = (_seconds ~/ 60).toString().padLeft(2, '0');
    final String s = (_seconds % 60).toString().padLeft(2, '0');
    return '$m:$s';
  }

  @override
  Widget build(BuildContext context) {
    return Container(
      color: Colors.black,
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: <Widget>[
          Icon(
            _playing ? Icons.play_circle_fill : Icons.pause_circle_outline,
            color: Colors.white,
            size: 40,
          ),
          const SizedBox(height: 6),
          Text(
            _time,
            style: const TextStyle(color: Colors.white, fontSize: 14),
          ),
          TextButton(
            onPressed: () => setState(() => _playing = !_playing),
            child: Text(
              _playing ? 'Пауза' : 'Играть',
              style: const TextStyle(color: Colors.white70, fontSize: 12),
            ),
          ),
        ],
      ),
    );
  }
}

class PipDemo extends StatefulWidget {
  const PipDemo({Key? key}) : super(key: key);

  @override
  _PipDemoState createState() => _PipDemoState();
}

class _PipDemoState extends State<PipDemo> {
  // Один ключ на весь плеер: по нему State переживает переезд
  final GlobalKey _videoKey = GlobalKey();

  static const double _threshold = 80;
  bool _floating = false;

  bool _onScroll(ScrollNotification n) {
    final bool shouldFloat = n.metrics.pixels > _threshold;
    if (shouldFloat != _floating) {
      setState(() => _floating = shouldFloat);
    }
    return false; // не глотаем уведомление — пусть идут дальше
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Картинка в картинке')),
      body: NotificationListener<ScrollNotification>(
        onNotification: _onScroll,
        child: Stack(
          children: <Widget>[
            ListView.builder(
              padding: const EdgeInsets.all(12),
              itemCount: 14,
              itemBuilder: (BuildContext context, int index) {
                if (index == 0) {
                  // Слот 1: плеер в центре страницы.
                  // Когда он уплывает в угол, на его месте
                  // остаётся заглушка того же размера — список не прыгает.
                  return Center(
                    child: Container(
                      width: 320,
                      height: 180,
                      margin: const EdgeInsets.only(bottom: 12),
                      decoration: BoxDecoration(
                        color: const Color(0xFFE8EAF6),
                        borderRadius: BorderRadius.circular(12),
                      ),
                      alignment: Alignment.center,
                      child: _floating
                          ? const Icon(Icons.videocam_off,
                              color: Color(0xFF9FA8DA))
                          // Без const: ключ неконстантный, и это правильно —
                          // const-ключ был бы общим для всех экземпляров
                          : SizedBox(
                              width: 320,
                              height: 180,
                              child: VideoBox(key: _videoKey),
                            ),
                    ),
                  );
                }
                return Card(
                  margin: const EdgeInsets.only(bottom: 12),
                  child: Padding(
                    padding: const EdgeInsets.all(14),
                    child: Column(
                      crossAxisAlignment: CrossAxisAlignment.start,
                      children: <Widget>[
                        Text(
                          'Статья №$index',
                          style: const TextStyle(
                              fontWeight: FontWeight.bold, fontSize: 16),
                        ),
                        const SizedBox(height: 6),
                        const Text(
                          'Прокрутите страницу, чтобы увидеть, как плеер '
                          'перелетает в правый нижний угол — и обратно, '
                          'когда вернётесь наверх. Счётчик времени на '
                          'плеере не сбрасывается: стейт жив.',
                        ),
                      ],
                    ),
                  ),
                );
              },
            ),
            // Слот 2: плавающее окно в правом нижнем углу.
            // Поверх списка, включая зону под AppBar.
            if (_floating)
              Positioned(
                right: 12,
                bottom: 12,
                width: 160,
                height: 90,
                child: VideoBox(key: _videoKey),
              ),
          ],
        ),
      ),
    );
  }
}
```
32. **Смена ориентации с перестройкой дерева:** Переместите блок фильтров из боковой панели планшета в нижнюю шторку смартфона с сохранением выбранных чекбоксов.

<img width="331" height="718" alt="image" src="https://github.com/user-attachments/assets/d012cb02-0f32-455f-b98a-866d1b244168" />

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(App());
}

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: CatalogScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

// ---------- Данные ----------

const List<String> _filters = <String>[
  'Электроника',
  'Одежда',
  'Книги',
  'Дом и сад',
  'Спорт',
  'Красота',
];

const List<String> _items = <String>[
  'Наушники беспроводные',
  'Худи оверсайз',
  'Роман «Мастер и Маргарита»',
  'Кашпо керамическое',
  'Скакалка скоростная',
  'Набор для ухода за кожей',
  'Умная колонка',
  'Джинсы прямые',
];

// ---------- Панель фильтров ----------
// Stateless нарочно: выбор хранится снаружи, поэтому панель
// можно свободно переносить между разметками без потерь.
class FiltersPanel extends StatelessWidget {
  final Set<String> selected;
  final ValueChanged<String> onToggle;

  const FiltersPanel({
    Key? key,
    required this.selected,
    required this.onToggle,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: <Widget>[
        Padding(
          padding: const EdgeInsets.fromLTRB(16, 12, 16, 4),
          child: Text(
            'Фильтры (${selected.length})',
            style: const TextStyle(fontWeight: FontWeight.bold, fontSize: 16),
          ),
        ),
        Expanded(
          child: ListView(
            children: <Widget>[
              for (final String f in _filters)
                CheckboxListTile(
                  value: selected.contains(f),
                  onChanged: (_) => onToggle(f),
                  title: Text(f),
                  dense: true,
                ),
            ],
          ),
        ),
      ],
    );
  }
}

// ---------- Экран ----------

class CatalogScreen extends StatefulWidget {
  const CatalogScreen({Key? key}) : super(key: key);

  @override
  _CatalogScreenState createState() => _CatalogScreenState();
}

class _CatalogScreenState extends State<CatalogScreen> {
  // Единственный источник истины по выбору.
  // Ориентация/перестройка дерева его не трогают.
  final Set<String> _selected = <String>{};

  void _toggle(String f) {
    setState(() {
      if (_selected.contains(f)) {
        _selected.remove(f);
      } else {
        _selected.add(f);
      }
    });
  }

  List<String> get _visibleItems {
    if (_selected.isEmpty) return _items;
    return _items
        .where((String i) => _selected.any((String f) => i.contains(f)))
        .toList();
  }

  void _openBottomSheet() {
    showModalBottomSheet<void>(
      context: context,
      isScrollControlled: true,
      shape: const RoundedRectangleBorder(
        borderRadius: BorderRadius.vertical(top: Radius.circular(16)),
      ),
      builder: (BuildContext sheetContext) {
        return SafeArea(
          child: SizedBox(
            height: MediaQuery.of(sheetContext).size.height * 0.55,
            child: FiltersPanel(
              selected: _selected,
              onToggle: _toggle,
            ),
          ),
        );
      },
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Каталог')),
      body: LayoutBuilder(
        builder: (BuildContext context, BoxConstraints constraints) {
          final bool isTablet = constraints.maxWidth >= 700;

          final Widget list = ListView.builder(
            padding: const EdgeInsets.all(12),
            itemCount: _visibleItems.length,
            itemBuilder: (BuildContext context, int index) {
              return Card(
                margin: const EdgeInsets.only(bottom: 10),
                child: ListTile(title: Text(_visibleItems[index])),
              );
            },
          );

          if (isTablet) {
            // Планшет: боковая панель слева
            return Row(
              children: <Widget>[
                SizedBox(
                  width: 260,
                  child: FiltersPanel(
                    selected: _selected,
                    onToggle: _toggle,
                  ),
                ),
                const VerticalDivider(width: 1),
                Expanded(child: list),
              ],
            );
          }

          // Смартфон: шторка по кнопке
          return Column(
            children: <Widget>[
              Padding(
                padding: const EdgeInsets.all(12),
                child: Row(
                  children: <Widget>[
                    OutlinedButton.icon(
                      onPressed: _openBottomSheet,
                      icon: const Icon(Icons.filter_list),
                      label: Text(
                        _selected.isEmpty
                            ? 'Фильтры'
                            : 'Фильтры · ${_selected.length}',
                      ),
                    ),
                    const SizedBox(width: 8),
                    if (_selected.isNotEmpty)
                      TextButton(
                        onPressed: () => setState(_selected.clear),
                        child: const Text('Сбросить'),
                      ),
                  ],
                ),
              ),
              Expanded(child: list),
            ],
          );
        },
      ),
    );
  }
}
```
33. **Анимация героя (Hero Animation) с кастомным ключом:** Настройте бесшовный перелет обложки книги из каталога на детальный экран.

<img width="329" height="714" alt="image" src="https://github.com/user-attachments/assets/d6a65ca4-5592-4225-bdaa-d175bb7f4975" />

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(App());
}

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: CatalogScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

// ---------- Данные ----------

class Book {
  final String id;
  final String title;
  final String author;
  final Color color;
  const Book(this.id, this.title, this.author, this.color);
}

const List<Book> _books = <Book>[
  Book('b1', 'Мастер и Маргарита', 'М. Булгаков', Color(0xFF5C6BC0)),
  Book('b2', 'Преступление и наказание', 'Ф. Достоевский', Color(0xFF8D6E63)),
  Book('b3', 'Война и мир', 'Л. Толстой', Color(0xFF66BB6A)),
  Book('b4', 'Анна Каренина', 'Л. Толстой', Color(0xFFEF5350)),
  Book('b5', 'Капитанская дочка', 'А. Пушкин', Color(0xFFFFB300)),
  Book('b6', 'Тихий Дон', 'М. Шолохов', Color(0xFF26A69A)),
];

/// Кастомный тег-ключ перелёта. Не строка и не GlobalKey:
/// свой класс со структурным равенством. Одинаковые id —
/// одинаковые теги, а равенство решает == и hashCode.
class HeroBookTag {
  final String id;
  const HeroBookTag(this.id);

  @override
  bool operator ==(Object other) =>
      other is HeroBookTag && other.id == id;

  @override
  int get hashCode => id.hashCode;
}

// ---------- Обложка ----------
// Один виджет на обоих экранах: во время полёта Hero
// анимирует именно его, и без совпадения кадров перелёт
// выглядит как подмена, а не как полёт.
class BookCover extends StatelessWidget {
  final Book book;
  final double? width;
  final double? height;

  const BookCover({
    Key? key,
    required this.book,
    this.width,
    this.height,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Container(
      width: width,
      height: height,
      decoration: BoxDecoration(
        gradient: LinearGradient(
          begin: Alignment.topLeft,
          end: Alignment.bottomRight,
          colors: <Color>[book.color, book.color.withOpacity(0.7)],
        ),
        borderRadius: BorderRadius.circular(8),
        boxShadow: <BoxShadow>[
          BoxShadow(
            color: Colors.black.withOpacity(0.25),
            blurRadius: 6,
            offset: const Offset(0, 3),
          ),
        ],
      ),
      padding: const EdgeInsets.all(10),
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: <Widget>[
          const Icon(Icons.menu_book, color: Colors.white70, size: 28),
          const SizedBox(height: 8),
          Text(
            book.title,
            textAlign: TextAlign.center,
            maxLines: 3,
            overflow: TextOverflow.ellipsis,
            style: const TextStyle(
              color: Colors.white,
              fontWeight: FontWeight.bold,
              fontSize: 13,
            ),
          ),
        ],
      ),
    );
  }
}

// ---------- Каталог ----------

class CatalogScreen extends StatelessWidget {
  const CatalogScreen({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Каталог книг')),
      body: GridView.count(
        crossAxisCount: 2,
        padding: const EdgeInsets.all(12),
        mainAxisSpacing: 12,
        crossAxisSpacing: 12,
        childAspectRatio: 0.72,
        children: <Widget>[
          for (final Book book in _books)
            Card(
              child: InkWell(
                borderRadius: BorderRadius.circular(8),
                onTap: () {
                  Navigator.of(context).push(
                    MaterialPageRoute<void>(
                      builder: (BuildContext context) =>
                          BookDetailScreen(book: book),
                    ),
                  );
                },
                child: Column(
                  children: <Widget>[
                    Expanded(
                      // Тег — экземпляр кастомного класса, свой на каждую книгу
                      child: Hero(
                        tag: HeroBookTag(book.id),
                        child: BookCover(book: book),
                      ),
                    ),
                    Padding(
                      padding: const EdgeInsets.all(8),
                      child: Text(
                        book.author,
                        style: const TextStyle(
                          fontSize: 12,
                          color: Colors.black54,
                        ),
                      ),
                    ),
                  ],
                ),
              ),
            ),
        ],
      ),
    );
  }
}

// ---------- Детальный экран ----------

class BookDetailScreen extends StatelessWidget {
  final Book book;
  const BookDetailScreen({Key? key, required this.book}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(book.title)),
      body: Center(
        child: SingleChildScrollView(
          padding: const EdgeInsets.all(24),
          child: Column(
            children: <Widget>[
              // Тот же кастомный тег с тем же id — перелёт сработает
              Hero(
                tag: HeroBookTag(book.id),
                child: BookCover(book: book, width: 180, height: 260),
              ),
              const SizedBox(height: 20),
              Text(
                book.author,
                style: const TextStyle(fontSize: 16, color: Colors.black54),
              ),
              const SizedBox(height: 8),
              const Text(
                'Классика русской литературы в подарочном издании. '
                'Твёрдый переплёт, ляссе, печать по требованию.',
                textAlign: TextAlign.center,
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```
34. **Переключение между режимами таблицы и списка:** Измените отображение каталога с `ListView` на `GridView` без перезагрузки изображений из сети.

<img width="330" height="720" alt="image" src="https://github.com/user-attachments/assets/64856a50-3cb1-4fb8-bfcf-b02943ace9c4" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: CatalogScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

// ---------- Данные ----------

class Product {
  final String name;
  final String price;
  final String url;
  final Color tint; // цвет запасной карточки, если картинка не загрузилась
  const Product(this.name, this.price, this.url, this.tint);
}

const List<Product> _products = <Product>[
  Product('Наушники беспроводные', '4 990 ₽',
      'https://picsum.photos/id/237/200/200', Color(0xFF90CAF9)),
  Product('Умная колонка', '7 450 ₽',
      'https://picsum.photos/id/1082/200/200', Color(0xFFA5D6A7)),
  Product('Фонарик походный', '1 290 ₽',
      'https://picsum.photos/id/1084/200/200', Color(0xFFFFCC80)),
  Product('Кружка керамическая', '690 ₽',
      'https://picsum.photos/id/1060/200/200', Color(0xFFCE93D8)),
  Product('Рюкзак городской', '3 590 ₽',
      'https://picsum.photos/id/175/200/200', Color(0xFF80CBC4)),
  Product('Часы наручные', '11 900 ₽',
      'https://picsum.photos/id/176/200/200', Color(0xFFF48FB1)),
  Product('Наушники накладные', '6 200 ₽',
      'https://picsum.photos/id/452/200/200', Color(0xFFBCAAA4)),
  Product('Термос 0.5 л', '1 890 ₽',
      'https://picsum.photos/id/312/200/200', Color(0xFFB0BEC5)),
];

class CatalogScreen extends StatefulWidget {
  const CatalogScreen({Key? key}) : super(key: key);

  @override
  _CatalogScreenState createState() => _CatalogScreenState();
}

class _CatalogScreenState extends State<CatalogScreen> {
  bool _isGrid = false;

  // Провайдеры создаются один раз на весь срок жизни экрана:
  // один и тот же NetworkImage с одним и тем же URL — один ключ
  // в ImageCache, второй сетевой загрузки не будет никогда.
  late final List<ImageProvider> _providers = <ImageProvider>[
    for (final Product p in _products) NetworkImage(p.url),
  ];

  // Диагностика прямо на экране: сколько картинок прогрето,
  // сколько упало. Если сеть недоступна — каталог всё равно работает.
  int _done = 0;
  int _failed = 0;

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addPostFrameCallback((_) => _warmCache());
  }

  Future<void> _warmCache() async {
    // Каждый precacheImage в отдельном try/catch: одна упавшая
    // картинка больше не блокирует остальные и весь интерфейс.
    for (int i = 0; i < _providers.length; i++) {
      try {
        await precacheImage(_providers[i], context);
        _done++;
      } catch (_) {
        _failed++;
      }
      if (mounted) setState(() {});
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Каталог'),
        actions: <Widget>[
          ToggleButtons(
            isSelected: <bool>[!_isGrid, _isGrid],
            onPressed: (int index) {
              setState(() => _isGrid = index == 1);
            },
            children: const <Widget>[
              Padding(
                padding: EdgeInsets.symmetric(horizontal: 12),
                child: Icon(Icons.view_list),
              ),
              Padding(
                padding: EdgeInsets.symmetric(horizontal: 12),
                child: Icon(Icons.grid_view),
              ),
            ],
          ),
          const SizedBox(width: 8),
        ],
      ),
      body: Column(
        children: <Widget>[
          Material(
            color: Colors.blueGrey.shade50,
            child: Padding(
              padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 6),
              child: Row(
                children: <Widget>[
                  const Icon(Icons.info_outline,
                      size: 16, color: Colors.blueGrey),
                  const SizedBox(width: 6),
                  Expanded(
                    child: Text(
                      'Кеш картинок: $_done из ${_products.length}'
                      '$_failedText · режим: ${_isGrid ? 'сетка' : 'список'}',
                      style: const TextStyle(fontSize: 12),
                    ),
                  ),
                ],
              ),
            ),
          ),
          Expanded(
            child: _isGrid ? _buildGrid() : _buildList(),
          ),
        ],
      ),
    );
  }

  String get _failedText => _failed == 0 ? '' : ' · ошибок: $_failed';

  Widget _productImage(Product product, ImageProvider provider,
      {double? width, double? height}) {
    return Image(
      image: provider,
      width: width,
      height: height,
      fit: BoxFit.cover,
      errorBuilder: (BuildContext context, Object error, StackTrace? stack) {
        // Если сеть заблокирована — вместо пустоты цветная карточка:
        // интерфейс жив, видно и то, что картинка не пришла.
        return Container(
          width: width,
          height: height,
          color: product.tint,
          alignment: Alignment.center,
          child: const Icon(Icons.image_not_supported,
              color: Colors.black38),
        );
      },
    );
  }

  Widget _buildList() {
    return ListView.builder(
      padding: const EdgeInsets.all(12),
      itemCount: _products.length,
      itemBuilder: (BuildContext context, int index) {
        final Product product = _products[index];
        return Card(
          margin: const EdgeInsets.only(bottom: 10),
          child: ListTile(
            leading: ClipRRect(
              borderRadius: BorderRadius.circular(6),
              child: _productImage(
                product,
                _providers[index],
                width: 56,
                height: 56,
              ),
            ),
            title: Text(product.name),
            subtitle: Text(product.price),
          ),
        );
      },
    );
  }

  Widget _buildGrid() {
    return GridView.builder(
      padding: const EdgeInsets.all(12),
      gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
        crossAxisCount: 2,
        mainAxisSpacing: 12,
        crossAxisSpacing: 12,
        childAspectRatio: 0.75,
      ),
      itemCount: _products.length,
      itemBuilder: (BuildContext context, int index) {
        final Product product = _products[index];
        return Card(
          clipBehavior: Clip.antiAlias,
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.stretch,
            children: <Widget>[
              Expanded(
                child: _productImage(product, _providers[index]),
              ),
              Padding(
                padding: const EdgeInsets.all(8),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: <Widget>[
                    Text(
                      product.name,
                      maxLines: 1,
                      overflow: TextOverflow.ellipsis,
                      style: const TextStyle(
                          fontWeight: FontWeight.bold, fontSize: 13),
                    ),
                    Text(
                      product.price,
                      style: const TextStyle(
                          color: Colors.black54, fontSize: 12),
                    ),
                  ],
                ),
              ),
            ],
          ),
        );
      },
    );
  }
}
```
35. **Сброс формы по таймауту:** При неактивности пользователя более 2 минут сбросьте состояние калькулятора кредита через подмену `UniqueKey`.

<img width="333" height="716" alt="image" src="https://github.com/user-attachments/assets/0fa3b510-4ae6-4227-bb78-52d1db181fc9" />

```dart
import 'dart:async';
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: LoanScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

// ---------- Форма калькулятора ----------
// Stateful: держит свои поля и результат. Никакого метода
// «сбросить всё» не нужно — сброс достигается подменой ключа.
class LoanForm extends StatefulWidget {
  const LoanForm({Key? key}) : super(key: key);

  @override
  _LoanFormState createState() => _LoanFormState();
}

class _LoanFormState extends State<LoanForm> {
  final TextEditingController _amount = TextEditingController();
  final TextEditingController _rate = TextEditingController();
  final TextEditingController _years = TextEditingController();
  double? _payment;

  @override
  void dispose() {
    _amount.dispose();
    _rate.dispose();
    _years.dispose();
    super.dispose();
  }

  void _calc() {
    final double? amount = double.tryParse(_amount.text.replaceAll(',', '.'));
    final double? rate = double.tryParse(_rate.text.replaceAll(',', '.'));
    final double? years = double.tryParse(_years.text.replaceAll(',', '.'));

    if (amount == null || rate == null || years == null ||
        amount <= 0 || rate < 0 || years <= 0) {
      setState(() => _payment = null);
      return;
    }

    final double monthlyRate = rate / 100 / 12;
    final int months = (years * 12).round();
    final double payment;
    if (monthlyRate == 0) {
      payment = amount / months;
    } else {
      final double k = _pow(1 + monthlyRate, months);
      payment = amount * monthlyRate * k / (k - 1);
    }
    setState(() => _payment = payment);
  }

  static double _pow(double x, int n) {
    double r = 1;
    for (int i = 0; i < n; i++) {
      r *= x;
    }
    return r;
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      crossAxisAlignment: CrossAxisAlignment.stretch,
      children: <Widget>[
        TextField(
          controller: _amount,
          keyboardType: TextInputType.number,
          decoration: const InputDecoration(
            labelText: 'Сумма кредита, ₽',
            border: OutlineInputBorder(),
          ),
        ),
        const SizedBox(height: 12),
        TextField(
          controller: _rate,
          keyboardType: TextInputType.number,
          decoration: const InputDecoration(
            labelText: 'Ставка, % в год',
            border: OutlineInputBorder(),
          ),
        ),
        const SizedBox(height: 12),
        TextField(
          controller: _years,
          keyboardType: TextInputType.number,
          decoration: const InputDecoration(
            labelText: 'Срок, лет',
            border: OutlineInputBorder(),
          ),
        ),
        const SizedBox(height: 16),
        ElevatedButton(onPressed: _calc, child: const Text('Рассчитать')),
        const SizedBox(height: 16),
        Text(
          _payment == null
              ? 'Введите данные и нажмите «Рассчитать»'
              : 'Платёж в месяц: ${_payment!.toStringAsFixed(0)} ₽',
          style: const TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
        ),
      ],
    );
  }
}

// ---------- Экран с детектором неактивности ----------

class LoanScreen extends StatefulWidget {
  const LoanScreen({Key? key}) : super(key: key);

  @override
  _LoanScreenState createState() => _LoanScreenState();
}

class _LoanScreenState extends State<LoanScreen> {
  static const Duration _idleTimeout = Duration(minutes: 2);

  Key _formKey = UniqueKey(); // <-- уникальный ключ формы
  Timer? _idleTimer;
  int _resets = 0;

  @override
  void initState() {
    super.initState();
    _restartIdleTimer();
  }

  void _restartIdleTimer() {
    _idleTimer?.cancel();
    _idleTimer = Timer(_idleTimeout, _resetForm);
  }

  void _onActivity() {
    // Любая активность сбрасывает отсчёт. Важно: сброс таймера
    // не пересоздаёт форму — State и введённые данные целы.
    _restartIdleTimer();
  }

  void _resetForm() {
    if (!mounted) return;
    setState(() {
      // Подмена ключа: у нового UniqueKey нет совпадений в старом
      // дереве, поэтому Flutter утилизирует старый элемент LoanForm
      // вместе со всем State и построит его с нуля.
      _formKey = UniqueKey();
      _resets++;
    });
  }

  @override
  void dispose() {
    _idleTimer?.cancel();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Калькулятор кредита')),
      body: Listener(
        onPointerDown: (_) => _onActivity(),
        onPointerMove: (_) => _onActivity(),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: <Widget>[
            Padding(
              padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 6),
              child: Text(
                'Форма сбросится после 2 минут без активности.'
                ' Сбросов: $_resets',
                style: const TextStyle(fontSize: 12, color: Colors.black45),
              ),
            ),
            Expanded(
              child: SingleChildScrollView(
                padding: const EdgeInsets.all(12),
                child: LoanForm(key: _formKey),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```
36. **Перемещение текстового редактора:** Переместите активное поле ввода текста из ленты комментариев в закрепленный футер без закрытия экранной клавиатуры.

<img width="331" height="717" alt="image" src="https://github.com/user-attachments/assets/2e91c881-d5b2-4a9d-a5a8-12462ec8c292" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key); // ← было: super(key = key)

  @override
  Widget build(BuildContext context) => const MaterialApp(home: _Screen());
}

class _Screen extends StatefulWidget {
  const _Screen({Key? key}) : super(key: key);

  @override
  _ScreenState createState() => _ScreenState();
}

class _ScreenState extends State<_Screen> {
  // Один фокус на всё время жизни экрана — главная гарантия
  final FocusNode _focus = FocusNode();
  final TextEditingController _ctrl = TextEditingController();

  bool _fieldInFooter = false;

  @override
  void dispose() {
    _focus.dispose();
    _ctrl.dispose();
    super.dispose();
  }

  Widget _field() => TextField(
        focusNode: _focus,
        controller: _ctrl,
        autocorrect: false,
        enableSuggestions: false,
        decoration: const InputDecoration(
          labelText: 'Новый комментарий',
          border: OutlineInputBorder(),
        ),
      );

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Комментарии')),
      body: ListView(
        padding: const EdgeInsets.all(12),
        children: <Widget>[
          // «Лента»
          for (int i = 0; i < 5; i++)
            Padding(
              padding: const EdgeInsets.only(bottom: 8),
              child: Card(
                child: ListTile(
                  title: Text('Комментарий $i'),
                  subtitle: Text('автор — пользователь $i'),
                ),
              ),
            ),
          // Поле в ленте (по умолчанию)
          if (!_fieldInFooter)
            _field(),
          Padding(
            padding: const EdgeInsets.symmetric(vertical: 8),
            child: Row(
              mainAxisAlignment: MainAxisAlignment.spaceEvenly,
              children: <Widget>[
                ElevatedButton(
                  onPressed: () => _focus.requestFocus(),
                  child: const Text('Вернуть фокус'),
                ),
                ElevatedButton(
                  onPressed: () =>
                      setState(() => _fieldInFooter = !_fieldInFooter),
                  child: Text(_fieldInFooter
                      ? 'Вернуть в ленту'
                      : 'Переместить в футер'),
                ),
              ],
            ),
          ),
        ],
      ),
      // «Закреплённый» футер: тот же _focus и тот же _ctrl
      bottomSheet: _fieldInFooter
          ? Container(
              color: Colors.grey.shade200,
              height: 72,
              padding: const EdgeInsets.all(8),
              child: Center(child: _field()),
            )
          : null,
    );
  }
}
```
37. **Интерактивная игра «Пятнашки»:** Сверстайте поле 4х4 с перемещением костяшек через `ValueKey` с проверкой условия победы.

<img width="331" height="718" alt="image" src="https://github.com/user-attachments/assets/437b66c9-a2fa-448d-a281-d342945d744c" />

```dart
import 'dart:math';
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: PuzzleScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class PuzzleScreen extends StatefulWidget {
  const PuzzleScreen({Key? key}) : super(key: key);

  @override
  _PuzzleScreenState createState() => _PuzzleScreenState();
}

class _PuzzleScreenState extends State<PuzzleScreen> {
  static const int _side = 4;

  // _board[i] — номер костяшки в клетке i (0..15) или null для пустой.
  // Решённое поле: _board[0] == 1, ..., _board[14] == 15, _board[15] == null.
  List<int?> _board = <int?>[];
  int _moves = 0;
  bool _won = false;
  final Random _random = Random();

  @override
  void initState() {
    super.initState();
    _board = List<int?>.generate(_side * _side, (int i) => i + 1)
      ..last = null;
    _shuffle();
  }

  int get _emptyIndex => _board.indexOf(null);

  void _shuffle() {
    // Перемешиваем случайными легальными ходами от решённого состояния.
    // Такая позиция гарантированно решаема: просто случайный шафл
    // списка дал бы примерно 50% нерешаемых раскладов.
    final List<int?> board = List<int?>.of(_board);
    int empty = board.indexOf(null);
    int prevEmpty = -1;
    for (int step = 0; step < 300; step++) {
      final int row = empty ~/ _side;
      final int col = empty % _side;
      final List<int> neighbors = <int>[];
      if (row > 0) neighbors.add(empty - _side);
      if (row < _side - 1) neighbors.add(empty + _side);
      if (col > 0) neighbors.add(empty - 1);
      if (col < _side - 1) neighbors.add(empty + 1);

      final int next = neighbors[_random.nextInt(neighbors.length)];
      if (next == prevEmpty) continue; // не откатываем только что сделанный ход
      prevEmpty = empty;

      final int tmp = board[next]!;
      board[next] = board[empty];
      board[empty] = tmp;
      empty = next;
    }
    setState(() {
      _board = board;
      _moves = 0;
      _won = false;
    });
  }

  bool _isNeighbor(int a, int other) {
    final int ra = a ~/ _side;
    final int ca = a % _side;
    final int ro = other ~/ _side;
    final int co = other % _side;
    return (ra == ro && (ca - co).abs() == 1) ||
        (ca == co && (ra - ro).abs() == 1);
  }

  bool _checkWin() {
    for (int i = 0; i < _side * _side - 1; i++) {
      if (_board[i] != i + 1) return false;
    }
    return true;
  }

  void _tapTile(int index) {
    if (_won) return;
    final int empty = _emptyIndex;
    if (!_isNeighbor(index, empty)) return; // ход только в соседнюю пустую клетку
    setState(() {
      _board[empty] = _board[index];
      _board[index] = null;
      _moves++;
      _won = _checkWin();
    });
  }

  Widget _tile(int index, int number, double cell) {
    final int row = index ~/ _side;
    final int col = index % _side;
    return AnimatedPositioned(
      // Ключ — по номеру костяшки, а не по позиции в списке детей:
      // Flutter сопоставляет тайлы по смыслу, элемент переезжает,
      // и AnimatedPositioned анимирует новый left/top.
      key: ValueKey<int>(number),
      duration: const Duration(milliseconds: 250),
      curve: Curves.easeOutCubic,
      left: col * cell,
      top: row * cell,
      width: cell,
      height: cell,
      child: GestureDetector(
        onTap: () => _tapTile(index),
        child: Padding(
          padding: const EdgeInsets.all(3),
          child: Material(
            color: Colors.indigo.shade400,
            borderRadius: BorderRadius.circular(10),
            elevation: 2,
            child: Center(
              child: Text(
                '$number',
                style: const TextStyle(
                  color: Colors.white,
                  fontSize: 24,
                  fontWeight: FontWeight.bold,
                ),
              ),
            ),
          ),
        ),
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Пятнашки')),
      body: Column(
        children: <Widget>[
          Padding(
            padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 8),
            child: Row(
              mainAxisAlignment: MainAxisAlignment.spaceBetween,
              children: <Widget>[
                Text('Ходы: $_moves',
                    style: const TextStyle(fontSize: 16)),
                ElevatedButton(
                  onPressed: _shuffle,
                  child: const Text('Перемешать'),
                ),
              ],
            ),
          ),
          Expanded(
            child: Center(
              child: AspectRatio(
                aspectRatio: 1,
                child: LayoutBuilder(
                  builder: (BuildContext context, BoxConstraints c) {
                    final double cell = c.maxWidth / _side;
                    return Container(
                      margin: const EdgeInsets.all(12),
                      decoration: BoxDecoration(
                        color: Colors.indigo.shade50,
                        borderRadius: BorderRadius.circular(12),
                      ),
                      child: Stack(
                        children: <Widget>[
                          for (int i = 0; i < _board.length; i++)
                            if (_board[i] != null)
                              _tile(i, _board[i]!, cell),
                        ],
                      ),
                    );
                  },
                ),
              ),
            ),
          ),
          Padding(
            padding: const EdgeInsets.all(12),
            child: Text(
              _won ? 'Победа! Решено за $_moves ходов' : 'Соберите числа от 1 до 15',
              style: TextStyle(
                fontSize: 16,
                fontWeight: FontWeight.bold,
                color: _won ? Colors.green : Colors.black45,
              ),
            ),
          ),
        ],
      ),
    );
  }
}
```
38. **Перезапуск Lottie-анимации салюта:** Перезапустите векторную анимацию победы кликом по экрану через `key = UniqueKey()`.

<img width="333" height="720" alt="image" src="https://github.com/user-attachments/assets/24e5e8ec-9f70-41ab-adcd-5122c5e8c46c" />

```dart
import 'dart:math';
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: WinScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class WinScreen extends StatefulWidget {
  const WinScreen({Key? key}) : super(key: key);

  @override
  _WinScreenState createState() => _WinScreenState();
}

class _WinScreenState extends State<WinScreen> {
  Key _fireworksKey = UniqueKey();
  int _restarts = 0;

  void _restart() {
    setState(() {
      // Новый UniqueKey не совпадает ни с чем в старом дереве:
      // Flutter утилизирует старый _FallbackFireworks вместе с его
      // AnimationController и строит новый, стартующий с кадра 0.
      _fireworksKey = UniqueKey();
      _restarts++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Победа!')),
      body: GestureDetector(
        behavior: HitTestBehavior.opaque, // тап ловится по всему экрану
        onTap: _restart,
        child: Column(
          children: <Widget>[
            Expanded(
              child: Padding(
                padding: const EdgeInsets.all(16),
                child: _FallbackFireworks(key: _fireworksKey),
              ),
            ),
            Padding(
              padding: const EdgeInsets.all(16),
              child: Text(
                'Нажмите в любом месте — салют заново. Перезапусков: $_restarts',
                textAlign: TextAlign.center,
                style: const TextStyle(fontSize: 14, color: Colors.black45),
              ),
            ),
          ],
        ),
      ),
    );
  }
}

// ---------- Фейерверк на чистом Flutter ----------

class _Spark {
  final double angle;
  final double speed;
  final double size;
  const _Spark(this.angle, this.speed, this.size);
}

class _Burst {
  final double start; // момент залпа, доля от общей длительности
  final Offset center; // нормированные координаты 0..1
  final Color color;
  final List<_Spark> sparks;
  const _Burst(this.start, this.center, this.color, this.sparks);
}

class _FallbackFireworks extends StatefulWidget {
  const _FallbackFireworks({Key? key}) : super(key: key);

  @override
  _FallbackFireworksState createState() => _FallbackFireworksState();
}

class _FallbackFireworksState extends State<_FallbackFireworks>
    with SingleTickerProviderStateMixin {
  // Контроллер принадлежит этому State — при подмене ключа он
  // умирает вместе со State, новый экземпляр стартует с 0.0.
  late final AnimationController _ctrl = AnimationController(
    vsync: this,
    duration: const Duration(seconds: 5),
  )..forward();

  late final List<_Burst> _bursts = _makeBursts();

  static List<_Burst> _makeBursts() {
    final Random rnd = Random();
    const List<Color> palette = <Color>[
      Color(0xFFFF5252),
      Color(0xFFFFD740),
      Color(0xFF40C4FF),
      Color(0xFF69F0AE),
      Color(0xFFFF4081),
      Color(0xFFB388FF),
    ];
    return <_Burst>[
      for (int i = 0; i < 6; i++)
        _Burst(
          i * 0.14,
          Offset(
            0.2 + rnd.nextDouble() * 0.6,
            0.15 + rnd.nextDouble() * 0.55,
          ),
          palette[i % palette.length],
          <_Spark>[
            for (int j = 0; j < 26; j++)
              _Spark(
                rnd.nextDouble() * 2 * pi,
                0.55 + rnd.nextDouble() * 0.45,
                1.5 + rnd.nextDouble() * 2.5,
              ),
          ],
        ),
    ];
  }

  @override
  void dispose() {
    _ctrl.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return AnimatedBuilder(
      animation: _ctrl,
      builder: (BuildContext context, Widget? _) {
        return CustomPaint(
          painter: _FireworksPainter(bursts: _bursts, t: _ctrl.value),
          size: Size.infinite,
        );
      },
    );
  }
}

class _FireworksPainter extends CustomPainter {
  final List<_Burst> bursts;
  final double t; // 0..1 — позиция на общем таймлайне

  const _FireworksPainter({required this.bursts, required this.t});

  @override
  void paint(Canvas canvas, Size size) {
    const double burstLen = 0.4; // длительность одного залпа
    final double maxRadius = size.shortestSide * 0.38;
    final Paint paint = Paint();

    for (final _Burst b in bursts) {
      final double local = (t - b.start) / burstLen;
      if (local <= 0 || local > 1) continue;

      final Offset c = Offset(
        b.center.dx * size.width,
        b.center.dy * size.height,
      );

      // Начальная вспышка: белый круг, сжимающийся за первые 20% залпа
      if (local < 0.2) {
        paint.color = Colors.white.withOpacity((1 - local / 0.2) * 0.9);
        canvas.drawCircle(c, 10 * (1 - local / 0.2) + 4, paint);
      }

      for (final _Spark s in b.sparks) {
        final double r = local * maxRadius * s.speed;
        // Искры разлетаются и «оседают» под собственным весом
        final Offset p = Offset(
          c.dx + cos(s.angle) * r,
          c.dy + sin(s.angle) * r + local * local * maxRadius * 0.35,
        );
        paint.color = b.color.withOpacity((1 - local) * 0.95);
        canvas.drawCircle(p, s.size * (1 - local * 0.5), paint);
      }
    }
  }

  @override
  bool shouldRepaint(covariant _FireworksPainter old) =>
      old.t != t || old.bursts != bursts;
}
```
39. **Кастомный слайдер сравнения двух экранов:** Реализуйте шторку разделения двух интерактивных виджетов с сохранением их внутреннего стейта.

<img width="335" height="721" alt="image" src="https://github.com/user-attachments/assets/8a068353-3400-4b24-ba25-f14bd891cfee" />
<img width="329" height="719" alt="image" src="https://github.com/user-attachments/assets/18dc2b77-d3ca-4414-bd5b-ee9cdbad1d76" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: CompareScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class CompareScreen extends StatefulWidget {
  const CompareScreen({Key? key}) : super(key: key);

  @override
  _CompareScreenState createState() => _CompareScreenState();
}

class _CompareScreenState extends State<CompareScreen> {
  // GlobalKeys: стейт панелей переживёт перемещение между слоями Stack
  // (кнопка «Поменять») и любую перестройку дерева вокруг них.
  final GlobalKey _keyA = GlobalKey();
  final GlobalKey _keyB = GlobalKey();

  double _fraction = 0.5; // позиция шторки, 0..1
  bool _aOnTop = true; // какая панель сейчас сверху (видна слева)

  void _drag(DragUpdateDetails d, double width) {
    setState(() {
      // Зажимаем в 5..95%, чтобы ни одна панель не исчезала целиком
      // и шторку всегда можно было схватить обратно.
      _fraction = (_fraction + d.delta.dx / width).clamp(0.05, 0.95);
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Сравнение экранов'),
        actions: <Widget>[
          TextButton(
            onPressed: () => setState(() => _aOnTop = !_aOnTop),
            child: const Text('Поменять',
                style: TextStyle(color: Colors.white)),
          ),
          const SizedBox(width: 8),
        ],
      ),
      body: LayoutBuilder(
        builder: (BuildContext context, BoxConstraints c) {
          final double w = c.maxWidth;
          return Stack(
            children: <Widget>[
              // Нижний слой: виден справа от шторки, слева накрыт верхним.
              Positioned.fill(
                child: _panel(
                  _aOnTop ? _keyB : _keyA,
                  _aOnTop ? Colors.deepPurple : Colors.teal,
                  _aOnTop ? 'Экран B' : 'Экран A',
                ),
              ),
              // Верхний слой: обрезан слева по позиции шторки.
              Positioned.fill(
                child: ClipRect(
                  clipper: _LeftClipper(fraction: _fraction),
                  child: _panel(
                    _aOnTop ? _keyA : _keyB,
                    _aOnTop ? Colors.teal : Colors.deepPurple,
                    _aOnTop ? 'Экран A' : 'Экран B',
                  ),
                ),
              ),
              // Шторка: узкая зона перетаскивания + белая линия с ручкой.
              Positioned(
                left: _fraction * w - 22,
                top: 0,
                bottom: 0,
                width: 44, // минимальный удобный тач-таргет
                child: GestureDetector(
                  behavior: HitTestBehavior.opaque,
                  onHorizontalDragUpdate: (DragUpdateDetails d) => _drag(d, w),
                  child: Stack(
                    children: <Widget>[
                      Center(child: Container(width: 2, color: Colors.white)),
                      Center(
                        child: Material(
                          color: Colors.white,
                          elevation: 4,
                          shape: const CircleBorder(),
                          child: SizedBox(
                            width: 40,
                            height: 40,
                            child: Icon(Icons.drag_handle,
                                color: Colors.blueGrey.shade700),
                          ),
                        ),
                      ),
                    ],
                  ),
                ),
              ),
            ],
          );
        },
      ),
    );
  }

  Widget _panel(GlobalKey key, MaterialColor color, String label) {
    return _CounterPanel(key: key, color: color, label: label);
  }
}

// Обрезает верхний слой слева направо до fraction ширины.
class _LeftClipper extends CustomClipper<Rect> {
  final double fraction;
  const _LeftClipper({required this.fraction});

  @override
  Rect getClip(Size size) =>
      Rect.fromLTWH(0, 0, size.width * fraction, size.height);

  @override
  bool shouldReclip(_LeftClipper old) => old.fraction != fraction;
}

// «Интерактивный экран»: счётчик + текстовое поле — чтобы было видно,
// что стейт (и нажатия, и набранный текст) переживает всё.
class _CounterPanel extends StatefulWidget {
  final MaterialColor color;
  final String label;
  const _CounterPanel({
    Key? key,
    required this.color,
    required this.label,
  }) : super(key: key);

  @override
  _CounterPanelState createState() => _CounterPanelState();
}

class _CounterPanelState extends State<_CounterPanel> {
  int _count = 0;
  final TextEditingController _text = TextEditingController();

  @override
  void dispose() {
    _text.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final MaterialColor color = widget.color;
    return Material(
      color: color.shade50,
      child: Padding(
        padding: const EdgeInsets.all(24),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: <Widget>[
            Text(
              widget.label,
              textAlign: TextAlign.center,
              style: TextStyle(
                fontSize: 20,
                fontWeight: FontWeight.bold,
                color: color.shade700,
              ),
            ),
            const SizedBox(height: 12),
            Text(
              '$_count',
              textAlign: TextAlign.center,
              style: TextStyle(fontSize: 48, color: color.shade800),
            ),
            const SizedBox(height: 12),
            Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: <Widget>[
                ElevatedButton(
                  onPressed: () => setState(() => _count--),
                  child: const Icon(Icons.remove),
                ),
                const SizedBox(width: 12),
                ElevatedButton(
                  onPressed: () => setState(() => _count++),
                  child: const Icon(Icons.add),
                ),
              ],
            ),
            const SizedBox(height: 12),
            TextField(
              controller: _text,
              decoration: InputDecoration(
                labelText: 'Заметка (сохранится при перетаскивании)',
                border: const OutlineInputBorder(),
                filled: true,
                fillColor: Colors.white,
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```
40. **Перенос виджета между вкладками таббара:** Переместите черновик письма из первой вкладки во вторую без потери введенного текста.



```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: MailScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class MailScreen extends StatefulWidget {
  const MailScreen({Key? key}) : super(key: key);

  @override
  _MailScreenState createState() => _MailScreenState();
}

class _MailScreenState extends State<MailScreen>
    with SingleTickerProviderStateMixin {
  late final TabController _tabs = TabController(
    length: 2,
    vsync: this,
  );

  // GlobalKey черновика: единственный экземпляр виджета, который
  // переезжает между вкладками со всем стейтом.
  final GlobalKey _draftKey = GlobalKey();
  bool _draftMoved = false;

  @override
  void dispose() {
    _tabs.dispose();
    super.dispose();
  }

  void _moveDraft() {
    setState(() => _draftMoved = true);
    // Уезд по ключу может «ослабить» фокус — вернём его в новое место.
    WidgetsBinding.instance.addPostFrameCallback((_) {
      if (mounted) _focusDraft();
    });
  }

  void _focusDraft() {
    final dynamic state = _draftKey.currentState;
    if (state != null) state.focusSubject();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Почта'),
        bottom: TabBar(
          controller: _tabs,
          tabs: const <Tab>[
            Tab(text: 'Входящие'),
            Tab(text: 'Черновики'),
          ],
        ),
      ),
      body: AnimatedBuilder(
        animation: _tabs,
        builder: (BuildContext context, Widget? _) {
          // Показываем содержимое активной вкладки. Черновик — один
          // и тот же виджет с одним GlobalKey: где бы он ни появился,
          // это тот же Element и тот же State.
          if (_tabs.index == 0) {
            return _inboxTab();
          }
          return _draftsTab();
        },
      ),
    );
  }

  Widget _inboxTab() {
    return Column(
      crossAxisAlignment: CrossAxisAlignment.stretch,
      children: <Widget>[
        Expanded(
          child: ListView(
            padding: const EdgeInsets.all(12),
            children: <Widget>[
              for (int i = 0; i < 4; i++)
                Card(
                  child: ListTile(
                    leading: CircleAvatar(
                      child: Text('${i + 1}'),
                    ),
                    title: Text('Письмо ${i + 1}'),
                    subtitle: Text('Тема письма номер ${i + 1}'),
                  ),
                ),
            ],
          ),
        ),
        // Черновик живёт здесь, пока его не «переехали».
        if (!_draftMoved) ...<Widget>[
          _DraftPanel(key: _draftKey),
          Padding(
            padding: const EdgeInsets.all(12),
            child: ElevatedButton.icon(
              onPressed: _moveDraft,
              icon: const Icon(Icons.drive_file_move),
              label: const Text('Переместить в «Черновики»'),
            ),
          ),
        ] else
          const Padding(
            padding: EdgeInsets.all(12),
            child: Text(
              'Черновик переехал во вкладку «Черновики»',
              textAlign: TextAlign.center,
              style: TextStyle(color: Colors.black45),
            ),
          ),
      ],
    );
  }

  Widget _draftsTab() {
    return Column(
      crossAxisAlignment: CrossAxisAlignment.stretch,
      children: <Widget>[
        Expanded(
          child: _draftMoved
              ? ListView(
                  padding: const EdgeInsets.all(12),
                  children: <Widget>[
                    // Тот же самый виджет: тот же GlobalKey, тот же State.
                    _DraftPanel(key: _draftKey),
                  ],
                )
              : const Center(
                  child: Text(
                    'Черновиков пока нет.\nНачните писать во «Входящих».',
                    textAlign: TextAlign.center,
                    style: TextStyle(color: Colors.black45),
                  ),
                ),
        ),
      ],
    );
  }
}

// ---------- Черновик: два поля и собственный стейт ----------

class _DraftPanel extends StatefulWidget {
  const _DraftPanel({Key? key}) : super(key: key);

  @override
  _DraftPanelState createState() => _DraftPanelState();
}

class _DraftPanelState extends State<_DraftPanel> {
  final TextEditingController _subject = TextEditingController();
  final TextEditingController _body = TextEditingController();
  final FocusNode _subjectFocus = FocusNode();

  // Публичный метод для возврата фокуса после переезда:
  // экран достаёт State через GlobalKey.
  void focusSubject() {
    _subjectFocus.requestFocus();
  }

  @override
  void dispose() {
    _subject.dispose();
    _body.dispose();
    _subjectFocus.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Card(
      margin: const EdgeInsets.all(12),
      child: Padding(
        padding: const EdgeInsets.all(12),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          mainAxisSize: MainAxisSize.min,
          children: <Widget>[
            Row(
              children: <Widget>[
                const Icon(Icons.drafts, size: 18, color: Colors.blueGrey),
                const SizedBox(width: 8),
                Text(
                  'Новое письмо',
                  style: TextStyle(
                    fontWeight: FontWeight.bold,
                    color: Colors.blueGrey.shade700,
                  ),
                ),
              ],
            ),
            const SizedBox(height: 12),
            TextField(
              controller: _subject,
              focusNode: _subjectFocus,
              decoration: const InputDecoration(
                labelText: 'Тема',
                border: OutlineInputBorder(),
              ),
            ),
            const SizedBox(height: 12),
            TextField(
              controller: _body,
              maxLines: 4,
              decoration: const InputDecoration(
                labelText: 'Текст письма',
                border: OutlineInputBorder(),
                alignLabelWithHint: true,
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```
### Блок 5: PageStorageKey, кэширование скролла и архитектура (41–50)

41. **Сохранение скролла в 4 вкладках BottomNavigationBar:** Обеспечьте независимое сохранение положения лент «Главная», «Поиск», «Уведомления» и «Профиль» через `PageStorageKey`.

<img width="331" height="715" alt="image" src="https://github.com/user-attachments/assets/c0bff3ea-cef6-4f15-80f3-36a134dafef8" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: FeedScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class FeedScreen extends StatefulWidget {
  const FeedScreen({Key? key}) : super(key: key);

  @override
  _FeedScreenState createState() => _FeedScreenState();
}

class _FeedScreenState extends State<FeedScreen> {
  int _tabIndex = 0;

  static const List<String> _titles = <String>[
    'Главная',
    'Поиск',
    'Уведомления',
    'Профиль',
  ];

  // Уникальный PageStorageKey на каждую ленту — вот и вся настройка.
  // Позиция скролла пишется в PageStorage при прокрутке и читается,
  // когда вкладка возвращается в дерево.
  static const List<PageStorageKey<String>> _scrollKeys = <PageStorageKey<String>>[
    PageStorageKey<String>('feed.home'),
    PageStorageKey<String>('feed.search'),
    PageStorageKey<String>('feed.notifications'),
    PageStorageKey<String>('feed.profile'),
  ];

  void _onTap(int i) => setState(() => _tabIndex = i);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(_titles[_tabIndex])),
      // Каждая вкладка уходит из дерева, когда неактивна, — но скролл
      // не теряется, потому что офсет уже записан под её ключом.
      body: _buildTab(_tabIndex),
      bottomNavigationBar: BottomNavigationBar(
        currentIndex: _tabIndex,
        onTap: _onTap,
        type: BottomNavigationBarType.fixed,
        items: const <BottomNavigationBarItem>[
          BottomNavigationBarItem(icon: Icon(Icons.home), label: 'Главная'),
          BottomNavigationBarItem(icon: Icon(Icons.search), label: 'Поиск'),
          BottomNavigationBarItem(
              icon: Icon(Icons.notifications), label: 'События'),
          BottomNavigationBarItem(icon: Icon(Icons.person), label: 'Профиль'),
        ],
      ),
    );
  }

  Widget _buildTab(int index) {
    return ListView.builder(
      key: _scrollKeys[index],
      padding: const EdgeInsets.all(12),
      itemCount: 60,
      itemBuilder: (BuildContext context, int i) {
        return Card(
          child: ListTile(
            leading: CircleAvatar(child: Text('${i + 1}')),
            title: Text('${_titles[index]} — карточка ${i + 1}'),
            subtitle: const Text('Прокрутите и переключите вкладку'),
          ),
        );
      },
    );
  }
}
```
42. **Вложенные горизонтальные карусели:** Сверстайте вертикальную ленту онлайн-кинотеатра с 10 горизонтальными подборками фильмов, сохранив скролл каждой подборки.

<img width="330" height="713" alt="image" src="https://github.com/user-attachments/assets/87ad8eb9-2a7b-44eb-894a-ab28c72d53f8" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: CinemaScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class _Movie {
  final int id;
  final String title;
  final int hue; // индекс в стандартной палитре — вместо реальных постеров
  const _Movie(this.id, this.title, this.hue);
}

class _Collection {
  final int id;
  final String title;
  final List<_Movie> movies;
  const _Collection(this.id, this.title, this.movies);
}

class CinemaScreen extends StatelessWidget {
  const CinemaScreen({Key? key}) : super(key: key);

  static const List<String> _collectionNames = <String>[
    'Новинки недели',
    'Топ 10 в России',
    'Боевики',
    'Комедии',
    'Фантастика',
    'Драмы',
    'Мультфильмы',
    'Ужастики',
    'Документальное',
    'Скоро в кинотеатре',
  ];

  static List<_Collection> _makeCollections() {
    return <_Collection>[
      for (int i = 0; i < _collectionNames.length; i++)
        _Collection(
          i,
          _collectionNames[i],
          <_Movie>[
            for (int j = 0; j < 12; j++)
              _Movie(
                i * 100 + j,
                'Фильм ${i + 1}.${j + 1}',
                (i * 3 + j) % Colors.primaries.length,
              ),
          ],
        ),
    ];
  }

  // Постер вместо сети: цветной градиент + название. Ни внешних
  // ресурсов, ни загрузок — учитывая капризы окружения, так надёжнее.
  Widget _poster(BuildContext context, _Collection c, _Movie m) {
    final MaterialColor base = Colors.primaries[m.hue];
    return GestureDetector(
      onTap: () {
        ScaffoldMessenger.of(context)
          ..hideCurrentSnackBar()
          ..showSnackBar(SnackBar(
            content: Text('${c.title}: «${m.title}» — открыли карточку'),
            duration: const Duration(seconds: 1),
          ));
      },
      child: Container(
        width: 120,
        margin: const EdgeInsets.only(right: 12),
        decoration: BoxDecoration(
          gradient: LinearGradient(
            begin: Alignment.topLeft,
            end: Alignment.bottomRight,
            colors: <Color>[base.shade300, base.shade700],
          ),
          borderRadius: BorderRadius.circular(12),
        ),
        child: Padding(
          padding: const EdgeInsets.all(10),
          child: Column(
            mainAxisAlignment: MainAxisAlignment.spaceBetween,
            crossAxisAlignment: CrossAxisAlignment.start,
            children: <Widget>[
              const Icon(Icons.play_circle_fill,
                  size: 28, color: Colors.white70),
              Text(
                m.title,
                style: const TextStyle(
                  color: Colors.white,
                  fontWeight: FontWeight.bold,
                  fontSize: 13,
                ),
                maxLines: 2,
                overflow: TextOverflow.ellipsis,
              ),
            ],
          ),
        ),
      ),
    );
  }

  Widget _section(BuildContext context, _Collection c) {
    return Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: <Widget>[
        Padding(
          padding: const EdgeInsets.fromLTRB(16, 12, 16, 8),
          child: Text(
            c.title,
            style: const TextStyle(
              fontSize: 18,
              fontWeight: FontWeight.bold,
            ),
          ),
        ),
        SizedBox(
          height: 200,
          // PageStorageKey — сердце демо: когда вертикальная лента
          // уничтожает улетевшую карусель, офсет уже записан в хранилище;
          // при возврате новый ListView стартует с того же места.
          child: ListView.builder(
            key: PageStorageKey<String>('cinema.carousel.${c.id}'),
            scrollDirection: Axis.horizontal,
            padding: const EdgeInsets.symmetric(horizontal: 16),
            itemCount: c.movies.length,
            itemBuilder: (BuildContext context, int j) =>
                _poster(context, c, c.movies[j]),
          ),
        ),
      ],
    );
  }

  @override
  Widget build(BuildContext context) {
    final List<_Collection> collections = _makeCollections();
    return Scaffold(
      appBar: AppBar(title: const Text('Онлайн-кинотеатр')),
      body: ListView.builder(
        // Сохранён и вертикальный скролл ленты — бонус от того же механизма.
        key: const PageStorageKey<String>('cinema.feed'),
        padding: const EdgeInsets.symmetric(vertical: 8),
        itemCount: collections.length,
        itemBuilder: (BuildContext context, int i) =>
            _section(context, collections[i]),
      ),
    );
  }
}
```
43. **Очистка сохраненного скролла при логауте:** Очистите кэш `PageStorage` при выходе пользователя из учетной записи.

<img width="328" height="718" alt="image" src="https://github.com/user-attachments/assets/6cd062ba-be55-49aa-8d67-1fab29aedc6a" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: LoginScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

// ---------- Вход ----------

class LoginScreen extends StatelessWidget {
  const LoginScreen({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Вход')),
      body: Center(
        child: ElevatedButton.icon(
          icon: const Icon(Icons.login),
          label: const Text('Войти (демо-аккаунт)'),
          // pushReplacement: маршрут с лентой получает СВОЙ свежий
          // PageStorageBucket — так вход всегда начинается с чистого кэша.
          onPressed: () => Navigator.of(context).pushReplacement(
            MaterialPageRoute<void>(builder: (_) => const FeedScreen()),
          ),
        ),
      ),
    );
  }
}

// ---------- Лента с четырьмя вкладками ----------

class FeedScreen extends StatefulWidget {
  const FeedScreen({Key? key}) : super(key: key);

  @override
  _FeedScreenState createState() => _FeedScreenState();
}

class _FeedScreenState extends State<FeedScreen> {
  int _tabIndex = 0;

  static const List<String> _titles = <String>[
    'Главная',
    'Поиск',
    'Уведомления',
    'Профиль',
  ];

  // Ключи для виджетов и те же значения строкой — для ручной очистки.
  static const List<PageStorageKey<String>> _scrollKeys =
      <PageStorageKey<String>>[
    PageStorageKey<String>('feed.home'),
    PageStorageKey<String>('feed.search'),
    PageStorageKey<String>('feed.notifications'),
    PageStorageKey<String>('feed.profile'),
  ];

  static const List<String> _storageIds = <String>[
    'feed.home',
    'feed.search',
    'feed.notifications',
    'feed.profile',
  ];

  void _logout() {
    // 1) Прямая очистка: пишем null под теми же идентификаторами.
    //    ScrollPosition при восстановлении прочитает null и встанет на 0.
    //    Именно так стирается сохранённый офсет: API «стереть всё»
    //    у PageStorageBucket нет — есть только перезапись.
    final PageStorageBucket bucket = PageStorage.of(context);
    for (final String id in _storageIds) {
      bucket.writeState(context, null, identifier: <String>[id]);
    }

    // 2) Гарантия: заменяем маршрут. Новый MaterialPageRoute приносит
    //    новый PageStorageBucket, старый (со всеми офсетами, включая
    //    возможные ключи, о которых мы забыли) умирает целиком.
    Navigator.of(context).pushReplacement(
      MaterialPageRoute<void>(builder: (_) => const LoginScreen()),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(_titles[_tabIndex]),
        actions: <Widget>[
          TextButton(
            onPressed: _logout,
            child: const Text('Выйти', style: TextStyle(color: Colors.white)),
          ),
          const SizedBox(width: 8),
        ],
      ),
      body: _buildTab(_tabIndex),
      bottomNavigationBar: BottomNavigationBar(
        currentIndex: _tabIndex,
        onTap: (int i) => setState(() => _tabIndex = i),
        type: BottomNavigationBarType.fixed,
        items: const <BottomNavigationBarItem>[
          BottomNavigationBarItem(icon: Icon(Icons.home), label: 'Главная'),
          BottomNavigationBarItem(icon: Icon(Icons.search), label: 'Поиск'),
          BottomNavigationBarItem(
              icon: Icon(Icons.notifications), label: 'События'),
          BottomNavigationBarItem(icon: Icon(Icons.person), label: 'Профиль'),
        ],
      ),
    );
  }

  Widget _buildTab(int index) {
    return ListView.builder(
      key: _scrollKeys[index],
      padding: const EdgeInsets.all(12),
      itemCount: 60,
      itemBuilder: (BuildContext context, int i) => Card(
        child: ListTile(
          leading: CircleAvatar(child: Text('${i + 1}')),
          title: Text('${_titles[index]} — карточка ${i + 1}'),
          subtitle: const Text('Прокрутите, затем выйдите и войдите снова'),
        ),
      ),
    );
  }
}
```
44. **Сохранение раскрытых категорий каталога:** Примените `PageStorageKey` к раскрывающимся блокам `ExpansionTile`, чтобы они оставались раскрытыми при возврате на экран.



```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: CatalogScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

// ---------- Модель каталога ----------

class _Category {
  final int id;
  final String title;
  final IconData icon;
  final List<String> items;
  const _Category(this.id, this.title, this.icon, this.items);
}

const List<_Category> _categories = <_Category>[
  _Category(1, 'Электроника', Icons.devices, <String>[
    'Смартфоны', 'Ноутбуки', 'Наушники', 'Телевизоры', 'Умные часы',
  ]),
  _Category(2, 'Дом и сад', Icons.chair, <String>[
    'Мебель', 'Освещение', 'Посуда', 'Текстиль', 'Инструменты',
  ]),
  _Category(3, 'Одежда', Icons.checkroom, <String>[
    'Мужская', 'Женская', 'Детская', 'Обувь', 'Аксессуары',
  ]),
  _Category(4, 'Спорт', Icons.fitness_center, <String>[
    'Тренажёры', 'Экипировка', 'Велосипеды', 'Туризм', 'Плавание',
  ]),
  _Category(5, 'Книги', Icons.menu_book, <String>[
    'Художественная', 'Нон-фикшн', 'Комиксы', 'Детские', 'Аудиокниги',
  ]),
  _Category(6, 'Автотовары', Icons.directions_car, <String>[
    'Шины', 'Масла', 'Аксессуары', 'Электроника', 'Химия',
  ]),
  _Category(7, 'Красота', Icons.face, <String>[
    'Уход', 'Парфюмерия', 'Макияж', 'Волосы', 'Мужская линия',
  ]),
  _Category(8, 'Продукты', Icons.shopping_basket, <String>[
    'Бакалея', 'Напитки', 'Сладости', 'Заморозка', 'Готовая еда',
  ]),
  _Category(9, 'Игрушки', Icons.toys, <String>[
    'Конструкторы', 'Настольные игры', 'Куклы', 'Транспорт', 'Творчество',
  ]),
  _Category(10, 'Зоотовары', Icons.pets, <String>[
    'Корма', 'Лежанки', 'Игрушки', 'Амуниция', 'Гигиена',
  ]),
  _Category(11, 'Хобби', Icons.palette, <String>[
    'Живопись', 'Музыка', 'Рукоделие', 'Сборные модели', 'Фотография',
  ]),
  _Category(12, 'Дача', Icons.yard, <String>[
    'Семена', 'Садовый инвентарь', 'Рассада', 'Удобрения', 'Полив',
  ]),
];

// ---------- Экран каталога ----------

class CatalogScreen extends StatelessWidget {
  const CatalogScreen({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Каталог')),
      body: ListView.builder(
        itemCount: _categories.length,
        itemBuilder: (BuildContext context, int i) {
          final _Category c = _categories[i];
          // PageStorageKey — единственная «настройка» сохранения:
          // ExpansionTile сам читает и сам пишет своё состояние раскрытия
          // в PageStorage под этим идентификатором.
          return ExpansionTile(
            key: PageStorageKey<String>('catalog.cat.${c.id}'),
            leading: Icon(c.icon),
            title: Text(c.title, style: const TextStyle(fontWeight: FontWeight.bold)),
            subtitle: Text('${c.items.length} подкатегорий'),
            children: <Widget>[
              for (int j = 0; j < c.items.length; j++)
                ListTile(
                  dense: true,
                  leading: Text('${j + 1}',
                      style: const TextStyle(color: Colors.blueGrey)),
                  title: Text(c.items[j]),
                  onTap: () {
                    // Уход на другой экран и назад — оригинальный маршрут
                    // остаётся в стеке, его PageStorageBucket жив, и
                    // раскрытые категории ждут нас на месте.
                    Navigator.of(context).push(MaterialPageRoute<void>(
                      builder: (_) => _ItemScreen(c.items[j]),
                    ));
                  },
                ),
            ],
          );
        },
      ),
    );
  }
}

// ---------- Карточка товара: чтобы было с чего возвращаться ----------

class _ItemScreen extends StatelessWidget {
  final String item;
  const _ItemScreen(this.item);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(item)),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            const Icon(Icons.inventory_2, size: 64, color: Colors.blueGrey),
            const SizedBox(height: 12),
            Text(
              '«$item» — список товаров',
              style: const TextStyle(fontSize: 16),
            ),
            const SizedBox(height: 8),
            const Text(
              'Разверните несколько категорий, зайдите сюда и вернитесь.',
              textAlign: TextAlign.center,
              style: TextStyle(color: Colors.black45),
            ),
            const SizedBox(height: 16),
            ElevatedButton(
              onPressed: () => Navigator.of(context).pop(),
              child: const Text('Назад в каталог'),
            ),
          ],
        ),
      ),
    );
  }
}
```
45. **Кэш введенных фильтров в модальном окне:** Сохраните выбранные параметры фильтра цен при многократном открытии диалогового окна.

<img width="332" height="719" alt="image" src="https://github.com/user-attachments/assets/c27bc01c-bae6-48b2-9dfe-44481e3d5ccb" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: CatalogScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

// ---------- Значения фильтра как неизменяемый объект ----------

@immutable
class PriceFilter {
  final double min;
  final double max;
  const PriceFilter({required this.min, required this.max});

  static const PriceFilter initial = PriceFilter(min: 1000, max: 50000);

  PriceFilter copyWith({double? min, double? max}) => PriceFilter(
        min: min ?? this.min,
        max: max ?? this.max,
      );

  @override
  bool operator ==(Object other) =>
      other is PriceFilter && other.min == min && other.max == max;

  @override
  int get hashCode => Object.hash(min, max);
}

// ---------- Экран каталога: владелец стейта фильтра ----------

class CatalogScreen extends StatefulWidget {
  const CatalogScreen({Key? key}) : super(key: key);

  @override
  _CatalogScreenState createState() => _CatalogScreenState();
}

class _CatalogScreenState extends State<CatalogScreen> {
  // Стейт фильтра живёт ЗДЕСЬ, на экране, а не в диалоге.
  // Диалог умирает при закрытии — экран нет, значения переживают
  // сколько угодно повторных открытий.
  PriceFilter _filter = PriceFilter.initial;

  Future<void> _openFilter() async {
    final PriceFilter? result = await showDialog<PriceFilter>(
      context: context,
      builder: (BuildContext context) => _PriceFilterDialog(
        // Текущие значения — в диалог при открытии.
        initial: _filter,
      ),
    );
    // Новые значения — из диалога через pop(result). null = закрыли
    // крестиком/тапом мимо: фильтр не трогаем.
    if (result != null) {
      setState(() => _filter = result);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Каталог'),
        actions: <Widget>[
          IconButton(
            icon: const Icon(Icons.tune),
            tooltip: 'Фильтры',
            onPressed: _openFilter,
          ),
        ],
      ),
      body: Column(
        crossAxisAlignment: CrossAxisAlignment.stretch,
        children: <Widget>[
          // Заметная полоска активного фильтра — сразу видно текущий стейт.
          Material(
            color: _filter == PriceFilter.initial
                ? Colors.blueGrey.shade50
                : Colors.teal.shade50,
            child: Padding(
              padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 10),
              child: Row(
                children: <Widget>[
                  Icon(Icons.filter_alt,
                      size: 18,
                      color: _filter == PriceFilter.initial
                          ? Colors.blueGrey
                          : Colors.teal),
                  const SizedBox(width: 8),
                  Expanded(
                    child: Text(
                      'Цена: ${_filter.min.round()} – ${_filter.max.round()} ₽'
                      '${_filter == PriceFilter.initial ? ' (по умолчанию)' : ''}',
                      style: TextStyle(
                        color: _filter == PriceFilter.initial
                            ? Colors.blueGrey.shade700
                            : Colors.teal.shade700,
                        fontWeight: FontWeight.w600,
                      ),
                    ),
                  ),
                  if (_filter != PriceFilter.initial)
                    TextButton(
                      onPressed: () =>
                          setState(() => _filter = PriceFilter.initial),
                      child: const Text('Сбросить'),
                    ),
                ],
              ),
            ),
          ),
          Expanded(
            child: ListView.builder(
              padding: const EdgeInsets.all(12),
              itemCount: 20,
              itemBuilder: (BuildContext context, int i) => Card(
                child: ListTile(
                  leading: CircleAvatar(child: Text('${i + 1}')),
                  title: Text('Товар ${i + 1}'),
                  subtitle: Text('Цена: ${(i + 1) * 2500} ₽'),
                  trailing: (i + 1) * 2500 >= _filter.min &&
                          (i + 1) * 2500 <= _filter.max
                      ? const Icon(Icons.check_circle,
                          color: Colors.green, size: 20)
                      : const Icon(Icons.remove_circle_outline,
                          color: Colors.grey, size: 20),
                ),
              ),
            ),
          ),
          Padding(
            padding: const EdgeInsets.all(12),
            child: OutlinedButton.icon(
              icon: const Icon(Icons.tune),
              label: const Text('Открыть фильтры — значения сохранены'),
              onPressed: _openFilter,
            ),
          ),
        ],
      ),
    );
  }
}

// ---------- Диалог: стейт-owned виджет, работает с копией значений ----------

class _PriceFilterDialog extends StatefulWidget {
  final PriceFilter initial;
  const _PriceFilterDialog({required this.initial});

  @override
  _PriceFilterDialogState createState() => _PriceFilterDialogState();
}

class _PriceFilterDialogState extends State<_PriceFilterDialog> {
  // Локальные значения — рабочая копия на время жизни диалога.
  // Не трогаем _filter родителя, пока пользователь не нажал «Применить»:
  // отменил — всё осталось как было.
  late PriceFilter _draft = widget.initial;

  void _apply() {
    Navigator.of(context).pop(_draft); // отдаём результат родителю
  }

  @override
  Widget build(BuildContext context) {
    return AlertDialog(
      title: const Text('Фильтр цены'),
      contentPadding: const EdgeInsets.fromLTRB(24, 20, 24, 8),
      content: SizedBox(
        width: double.maxFinite,
        child: Column(
          mainAxisSize: MainAxisSize.min,
          crossAxisAlignment: CrossAxisAlignment.start,
          children: <Widget>[
            Text(
              'От ${_draft.min.round()} до ${_draft.max.round()} ₽',
              style: const TextStyle(fontSize: 18, fontWeight: FontWeight.w600),
            ),
            RangeSlider(
              values: RangeValues(_draft.min, _draft.max),
              min: 0,
              max: 100000,
              divisions: 100,
              labels: RangeLabels(
                '${_draft.min.round()} ₽',
                '${_draft.max.round()} ₽',
              ),
              onChanged: (RangeValues v) {
                // Защита от «перехлёста» ручек друг через друга.
                setState(() {
                  _draft = _draft.copyWith(min: v.start, max: v.end);
                });
              },
            ),
            const SizedBox(height: 8),
            Text(
              'Показано товаров в диапазоне: '
              '$_count',
              style: const TextStyle(color: Colors.black54, fontSize: 13),
            ),
          ],
        ),
      ),
      actions: <Widget>[
        TextButton(
          onPressed: () {
            // Сброс к дефолту внутри черновика: «Применить» — подтвердит,
            // закрытие мимо — вернёт прежний фильтр.
            setState(() => _draft = PriceFilter.initial);
          },
          child: const Text('Сброс'),
        ),
        TextButton(
          onPressed: () => Navigator.of(context).pop(), // отмена без изменений
          child: const Text('Отмена'),
        ),
        ElevatedButton(
          onPressed: _apply,
          child: const Text('Применить'),
        ),
      ],
    );
  }

  int get _count {
    int count = 0;
    for (int i = 1; i <= 20; i++) {
      if (i * 2500 >= _draft.min && i * 2500 <= _draft.max) count++;
    }
    return count;
  }
}
```
46. **Оптимизация производительности вложенных списков:** Замените медленные `GlobalKey` на `ValueKey` в списке из 1000 элементов и сравните время рендеринга кадра.



```dart
import 'package:flutter/foundation.dart';
import 'package:flutter/material.dart';
import 'package:flutter/scheduler.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: BenchScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

// ---------- Данные: одни и те же 1000 элементов для обеих вкладок ----------

class _Item {
  final int id;
  final String title;
  const _Item(this.id, this.title);
}

final List<_Item> _items = <_Item>[
  for (int i = 0; i < 1000; i++) _Item(i, 'Элемент $i'),
];

// ---------- Экран-бенчмарк ----------

class BenchScreen extends StatefulWidget {
  const BenchScreen({Key? key}) : super(key: key);

  @override
  _BenchScreenState createState() => _BenchScreenState();
}

class _BenchScreenState extends State<BenchScreen>
    with SingleTickerProviderStateMixin {
  late final TabController _tabs = TabController(length: 2, vsync: this);

  // Сбор статистики кадров: движок присылает timings после каждого кадра,
  // мы копим только те, что попали в активную вкладку.
  final Map<int, List<double>> _buildUs = <int, List<double>>{};
  final Map<int, List<double>> _rasterUs = <int, List<double>>{};
  int _activeTab = 0;

  bool _refreshScheduled = false;

  @override
  void initState() {
    super.initState();
    SchedulerBinding.instance.addTimingsCallback(_onTimings);
    _tabs.addListener(() => setState(() => _activeTab = _tabs.index));
  }

  void _onTimings(List<FrameTiming> timings) {
    for (final FrameTiming t in timings) {
      _buildUs.putIfAbsent(_activeTab, () => <double>[]).add(
            t.buildDuration.inMicroseconds.toDouble(),
          );
      _rasterUs.putIfAbsent(_activeTab, () => <double>[]).add(
            t.rasterDuration.inMicroseconds.toDouble(),
          );
    }
    // Оверлей обновлять на каждый кадр дорого; раз в секунду достаточно.
    if (mounted && !_refreshScheduled) {
      _refreshScheduled = true;
      Future<void>.delayed(const Duration(seconds: 1), () {
        _refreshScheduled = false;
        if (mounted) setState(() {});
      });
    }
  }

  String _statsLine(List<double>? samples) {
    if (samples == null || samples.isEmpty) return '—';
    final List<double> sorted = <double>[...samples]..sort();
    final double avg =
        samples.reduce((double a, double b) => a + b) / samples.length;
    final double p95 = sorted[(sorted.length * 0.95).floor().clamp(
          0,
          sorted.length - 1,
        )];
    return 'avg ${avg.toStringAsFixed(1)} мс, p95 ${p95.toStringAsFixed(1)} мс '
        '(n=${samples.length})';
  }

  @override
  void dispose() {
    SchedulerBinding.instance.removeTimingsCallback(_onTimings);
    _tabs.dispose();
    super.dispose();
  }

  void _reset() {
    setState(() {
      _buildUs.clear();
      _rasterUs.clear();
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('GlobalKey vs ValueKey — 1000 элементов'),
        actions: <Widget>[
          TextButton(
            onPressed: _reset,
            child: const Text('Сброс',
                style: TextStyle(color: Colors.white)),
          ),
          const SizedBox(width: 8),
        ],
        bottom: TabBar(
          controller: _tabs,
          tabs: const <Tab>[
            Tab(text: 'GlobalKey'),
            Tab(text: 'ValueKey'),
          ],
        ),
      ),
      body: TabBarView(
        controller: _tabs,
        children: <Widget>[
          _BenchmarkList(items: _items, useGlobalKey: true),
          _BenchmarkList(items: _items, useGlobalKey: false),
        ],
      ),
      bottomNavigationBar: Container(
        color: Colors.blueGrey.shade50,
        padding: const EdgeInsets.all(12),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: <Widget>[
            Text('GlobalKey — build: ${_statsLine(_buildUs[0])}'),
            Text('GlobalKey — raster: ${_statsLine(_rasterUs[0])}'),
            Text('ValueKey  — build: ${_statsLine(_buildUs[1])}'),
            Text('ValueKey  — raster: ${_statsLine(_rasterUs[1])}'),
            const SizedBox(height: 4),
            Text(
              'Проскролльте обе вкладки с ускорением и сравните build-времена. '
              'Профиль «волосатой» стадии — в DevTools → Performance.',
              style: TextStyle(fontSize: 12, color: Colors.blueGrey.shade700),
            ),
          ],
        ),
      ),
    );
  }
}

// ---------- Список: один код, два типа ключей ----------

class _BenchmarkList extends StatelessWidget {
  final List<_Item> items;
  final bool useGlobalKey;
  const _BenchmarkList({
    Key? key,
    required this.items,
    required this.useGlobalKey,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      padding: const EdgeInsets.all(12),
      itemCount: items.length,
      itemBuilder: (BuildContext context, int i) {
        final _Item item = items[i];
        return _ItemCard(
          item: item,
          // Единственное различие вкладок — тип ключа. Все прочие затраты
          // (карточки, текст, декорации) идентичны, так что разница
          // в кадрах — заслуга именно ключей.
          key: useGlobalKey
              ? GlobalKey(debugLabel: 'item-${item.id}')
              : ValueKey<int>(item.id),
        );
      },
    );
  }
}

class _ItemCard extends StatefulWidget {
  final _Item item;
  const _ItemCard({required this.item, super.key});

  @override
  _ItemCardState createState() => _ItemCardState();
}

class _ItemCardState extends State<_ItemCard> {
  int _taps = 0;

  @override
  Widget build(BuildContext context) {
    return Card(
      child: ListTile(
        leading: CircleAvatar(child: Text('${widget.item.id}')),
        title: Text(widget.item.title),
        subtitle: Text('Нажатий: $_taps'),
        onTap: () => setState(() => _taps++),
      ),
    );
  }
}
```
47. **Служебный KeyedSubtree для внешнего виджета:** Оберните веб-вью виджет сторонней библиотеки в `KeyedSubtree` для корректного переключения вкладок.



```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: HomeScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

// ============================================================
// «Сторонний» веб-вью: имитация виджета из библиотеки.
// В реальном проекте на его месте — WebViewWidget из
// webview_flutter. Стейт целиком внутри: поле поиска,
// прокрутка страницы. Наружу не отдаётся ничего.
// ============================================================

class ExternalWebView extends StatefulWidget {
  final MaterialColor tint;
  const ExternalWebView({Key? key, required this.tint}) : super(key: key);

  @override
  State<ExternalWebView> createState() => _ExternalWebViewState();
}

class _ExternalWebViewState extends State<ExternalWebView> {
  // Статический счётчик экземпляров: если Element пережил переезд —
  // номер не меняется; если стейт умер и виджет пересоздали — растёт.
  static int _instances = 0;
  int _myInstance = 0;

  final TextEditingController _query = TextEditingController();
  final ScrollController _scroll = ScrollController();

  @override
  void initState() {
    super.initState();
    _myInstance = ++_instances;
    _query.addListener(() {
      if (mounted) setState(() {});
    });
    _scroll.addListener(() {
      if (mounted) setState(() {});
    });
  }

  @override
  void dispose() {
    _query.dispose();
    _scroll.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Material(
      color: widget.tint.shade50,
      child: Column(
        children: <Widget>[
          Padding(
            padding: const EdgeInsets.fromLTRB(12, 12, 12, 4),
            child: TextField(
              controller: _query,
              decoration: InputDecoration(
                isDense: true,
                prefixIcon: const Icon(Icons.search),
                hintText: 'Поиск по сайту (стейт внутри веб-вью)',
                border: const OutlineInputBorder(),
                filled: true,
                fillColor: Colors.white,
              ),
            ),
          ),
          Expanded(
            child: ListView.builder(
              controller: _scroll,
              padding: const EdgeInsets.fromLTRB(12, 8, 12, 8),
              itemCount: 30,
              itemBuilder: (BuildContext context, int i) {
                final MaterialColor c =
                    Colors.primaries[(i * 5) % Colors.primaries.length];
                return Container(
                  height: 84,
                  margin: const EdgeInsets.only(bottom: 8),
                  padding: const EdgeInsets.all(12),
                  decoration: BoxDecoration(
                    color: Colors.white,
                    borderRadius: BorderRadius.circular(12),
                    border: Border.all(color: c.shade200),
                  ),
                  child: Row(
                    children: <Widget>[
                      CircleAvatar(
                        backgroundColor: c.shade300,
                        child: Text('${i + 1}'),
                      ),
                      const SizedBox(width: 12),
                      Expanded(
                        child: Text(
                          'Статья ${i + 1} — материал с сайта',
                          style: TextStyle(
                            fontWeight: FontWeight.w600,
                            color: c.shade800,
                          ),
                        ),
                      ),
                    ],
                  ),
                );
              },
            ),
          ),
          Container(
            color: widget.tint.shade100,
            padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 8),
            child: Text(
              'Экземпляр №$_myInstance · прокрутка '
              '${_scroll.hasClients ? _scroll.offset.round() : 0} px · '
              'в поиске: «${_query.text.isEmpty ? '—' : _query.text}»',
              style: TextStyle(fontSize: 12, color: widget.tint.shade800),
            ),
          ),
        ],
      ),
    );
  }
}

// ============================================================
// Экран: две вкладки + полноэкранный режим веб-вью.
// ============================================================

class HomeScreen extends StatefulWidget {
  const HomeScreen({Key? key}) : super(key: key);

  @override
  State<HomeScreen> createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  static const List<String> _titles = <String>['Просмотр', 'Чат'];

  int _tab = 0;
  bool _fullscreen = false;
  bool _useKey = true;

  // GlobalKey создаётся ОДИН раз, в поле State. GlobalKey() внутри
  // build — классическая ошибка: новый ключ на каждой пересборке,
  // Flutter считает виджет «другим» и пересоздаёт стейт.
  final GlobalKey _webKey = GlobalKey();

  Widget _webViewHost() {
    final ExternalWebView web = ExternalWebView(tint: Colors.teal);
    // KeyedSubtree — нейтральная обёртка «ради ключа»: не меняет layout
    // и не лезет в конструктор чужого виджета со своими требованиями.
    return _useKey ? KeyedSubtree(key: _webKey, child: web) : web;
  }

  Widget _chatTab() {
    return ListView(
      padding: const EdgeInsets.all(12),
      children: <Widget>[
        for (int i = 0; i < 8; i++)
          Card(
            child: ListTile(
              leading: CircleAvatar(child: Text('${i + 1}')),
              title: Text('Сообщение ${i + 1}'),
              subtitle:
                  const Text('Вкладки смонтированы всегда — веб-вью не трогается'),
            ),
          ),
      ],
    );
  }

  Widget _placeholder(String text) {
    return Container(
      color: Colors.blueGrey.shade50,
      alignment: Alignment.center,
      padding: const EdgeInsets.all(24),
      child: Text(
        text,
        textAlign: TextAlign.center,
        style: const TextStyle(color: Colors.blueGrey),
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(_fullscreen ? 'Веб-вью на весь экран' : _titles[_tab]),
        actions: <Widget>[
          if (_tab == 0)
            IconButton(
              tooltip: _fullscreen ? 'Свернуть' : 'На весь экран',
              icon: Icon(
                  _fullscreen ? Icons.fullscreen_exit : Icons.fullscreen),
              onPressed: () => setState(() => _fullscreen = !_fullscreen),
            ),
          const SizedBox(width: 4),
        ],
      ),
      body: Stack(
        children: <Widget>[
          // Вкладка «Просмотр»: смонтирована всегда (Offstage), поэтому
          // переключение вкладок вообще не выгружает веб-вью.
          Offstage(
            offstage: _tab != 0,
            child: _fullscreen
                ? _placeholder(
                    'Веб-вью сейчас на весь экран.\nСверните — вернётся сюда со всем стейтом.')
                : Column(
                    children: <Widget>[
                      SwitchListTile(
                        title: const Text(
                            'Обернуть в KeyedSubtree (GlobalKey)'),
                        subtitle: const Text(
                            'Выключите и повторите «на весь экран» — увидите потерю стейта'),
                        value: _useKey,
                        onChanged: (bool v) => setState(() => _useKey = v),
                      ),
                      Expanded(child: _webViewHost()),
                    ],
                  ),
          ),
          // Вкладка «Чат»: тоже всегда смонтирована.
          Offstage(offstage: _tab != 1, child: _chatTab()),
          // Полноэкранный режим: веб-вью переезжает сюда ТЕМ ЖЕ кадром,
          // что и уходит из вкладки. Репарентинг по GlobalKey работает
          // только внутри одного кадра — это не стейт-хранилище, а
          // «перенос Element'а между родителями».
          if (_fullscreen) Positioned.fill(child: _webViewHost()),
        ],
      ),
      bottomNavigationBar: BottomNavigationBar(
        currentIndex: _tab,
        onTap: (int i) => setState(() => _tab = i),
        type: BottomNavigationBarType.fixed,
        items: const <BottomNavigationBarItem>[
          BottomNavigationBarItem(icon: Icon(Icons.public), label: 'Просмотр'),
          BottomNavigationBarItem(icon: Icon(Icons.chat_bubble), label: 'Чат'),
        ],
      ),
    );
  }
}
```
48. **Динамический генератор ключей сущностей:** Разработайте утилитный класс `KeyFactory`, генерирующий типобезопасные ключи на основе составных ID сущностей.

<img width="330" height="719" alt="image" src="https://github.com/user-attachments/assets/69a6d217-0ce2-434e-9dbe-44464ca36a1b" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: FeedScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

// ============================================================
// Ключевая часть: Keys — фабрика типобезопасных ключей.
// ============================================================

/// Единая точка конструирования ключей приложения.
///
/// Конвенция: в build нигде не пишем ValueKey(...) руками — все
/// ключи проходят через Keys. Так все пространства имён видны в
/// одном месте, и нельзя случайно получить коллизию.
///
/// Внутри — записи (records, Dart 3): ключ равен другому только
/// при совпадении И kind, И идентификатора. Структурное равенство
/// записей делает сравнение корректным, а типобезопасность —
/// компиляторной, а не «на честном слове конвенции».
class Keys {
  Keys._();

  /// Сущность с числовым идентификатором.
  /// Keys.byId('chat', 5) != Keys.byId('ad', 5):
  /// разные kind → разные записи → разные ключи.
  static ValueKey<(String, int)> byId(String kind, int id) =>
      ValueKey<(String, int)>((kind, id));

  /// Сущность со строковым идентификатором: slug, uuid, логин.
  static ValueKey<(String, String)> bySlug(String kind, String slug) =>
      ValueKey<(String, String)>((kind, slug));

  /// Составной идентификатор: сущность внутри родителя —
  /// сообщение в чате, пункт внутри категории.
  static ValueKey<(String, int, int)> childOf(
    String kind,
    int parentId,
    int childId,
  ) =>
      ValueKey<(String, int, int)>((kind, parentId, childId));

  /// Именованные слоты интерфейса: вкладки, панели.
  static ValueKey<String> tab(String name) => ValueKey<String>('tab:$name');

  /// Ключи для сохранения скролла — со стабильным префиксом scope.
  static PageStorageKey<String> storage(String scope) =>
      PageStorageKey<String>('storage:$scope');
}

// ============================================================
// Данные: два типа сущностей с ПЕРЕСЕКАЮЩИМИСЯ id.
// ============================================================

class ChatMsg {
  final int id;
  final String author;
  const ChatMsg(this.id, this.author);
}

class PromoAd {
  final int id;
  final String brand;
  const PromoAd(this.id, this.brand);
}

final List<ChatMsg> _chats = <ChatMsg>[
  for (int i = 1; i <= 10; i++) ChatMsg(i, 'Собеседник $i'),
];

final List<PromoAd> _ads = <PromoAd>[
  for (int i = 1; i <= 10; i++) PromoAd(i, 'Бренд $i'),
];

// ============================================================
// Строка ленты: стейт внутри (лайк + счётчик тапов).
// Именно он «перетекает» между сущностями при наивных ключах.
// ============================================================

class _FeedRow extends StatefulWidget {
  final String badge;
  final String title;
  final MaterialColor color;
  final IconData icon;
  final VoidCallback? onTap;

  const _FeedRow({
    Key? key,
    required this.badge,
    required this.title,
    required this.color,
    required this.icon,
    this.onTap,
  }) : super(key: key);

  @override
  State<_FeedRow> createState() => _FeedRowState();
}

class _FeedRowState extends State<_FeedRow> {
  bool _liked = false;
  int _taps = 0;

  @override
  Widget build(BuildContext context) {
    return Card(
      child: ListTile(
        leading: CircleAvatar(
          backgroundColor: widget.color.shade200,
          child: Icon(widget.icon, size: 20, color: widget.color.shade800),
        ),
        title: Text(widget.title),
        subtitle: Text(
          '${widget.badge} · лайк: ${_liked ? 'да' : 'нет'} · тапов: $_taps',
        ),
        onTap: widget.onTap,
        trailing: IconButton(
          icon: Icon(
            _liked ? Icons.favorite : Icons.favorite_border,
            color: _liked ? Colors.red : null,
          ),
          onPressed: () => setState(() {
            _liked = !_liked;
            _taps++;
          }),
        ),
      ),
    );
  }
}

// ============================================================
// Лента: переключатель типов сущностей + выключатель наивных ключей.
// ============================================================

enum _Mode { chats, ads }

class FeedScreen extends StatefulWidget {
  const FeedScreen({Key? key}) : super(key: key);

  @override
  State<FeedScreen> createState() => _FeedScreenState();
}

class _FeedScreenState extends State<FeedScreen> {
  _Mode _mode = _Mode.chats;
  bool _naiveKeys = false;
  List<int> _order = <int>[for (int i = 1; i <= 10; i++) i];

  void _shuffle() => setState(() {
        final List<int> copy = <int>[..._order]..shuffle();
        _order = copy;
      });

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('KeyFactory — лента')),
      body: Column(
        crossAxisAlignment: CrossAxisAlignment.stretch,
        children: <Widget>[
          Padding(
            padding: const EdgeInsets.fromLTRB(12, 8, 12, 0),
            child: SegmentedButton<_Mode>(
              segments: const <ButtonSegment<_Mode>>[
                ButtonSegment<_Mode>(
                    value: _Mode.chats, label: Text('Сообщения')),
                ButtonSegment<_Mode>(value: _Mode.ads, label: Text('Реклама')),
              ],
              selected: <_Mode>{_mode},
              onSelectionChanged: (Set<_Mode> s) =>
                  setState(() => _mode = s.first),
            ),
          ),
          SwitchListTile(
            title: const Text('Наивные ключи: ValueKey(id) без kind'),
            subtitle: const Text(
              'Включите, полайкайте сообщения, переключитесь на рекламу — '
              'лайки перетекут на бренды с теми же id',
            ),
            value: _naiveKeys,
            onChanged: (bool v) => setState(() => _naiveKeys = v),
          ),
          Expanded(
            child: ListView.builder(
              padding: const EdgeInsets.fromLTRB(12, 0, 12, 12),
              itemCount: _order.length,
              itemBuilder: (BuildContext context, int i) {
                final int id = _order[i];
                if (_mode == _Mode.chats) {
                  final ChatMsg m = _chats[id - 1];
                  return _FeedRow(
                    // Ключ создаётся фабрикой — единственной точкой.
                    // kind отделяет чаты от рекламы: ValueKey<int>(5)
                    // для чата и для рекламы — это РАВНЫЕ ключи,
                    // а (chat, 5) и (ad, 5) — разные.
                    key: _naiveKeys
                        ? ValueKey<int>(id)
                        : Keys.byId('chat', id),
                    badge: 'Чат #$id',
                    title: m.author,
                    color: Colors.indigo,
                    icon: Icons.chat_bubble_outline,
                    onTap: () => Navigator.of(context).push(
                      MaterialPageRoute<void>(
                        builder: (_) => ChatScreen(chatId: m.id),
                      ),
                    ),
                  );
                }
                final PromoAd a = _ads[id - 1];
                return _FeedRow(
                  key: _naiveKeys ? ValueKey<int>(id) : Keys.byId('ad', id),
                  badge: 'Реклама #$id',
                  title: a.brand,
                  color: Colors.orange,
                  icon: Icons.campaign,
                );
              },
            ),
          ),
          Container(
            color: Colors.blueGrey.shade50,
            padding: const EdgeInsets.all(12),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.stretch,
              children: <Widget>[
                Text(
                  _naiveKeys
                      ? 'Режим наивных ключей: State переиспользуется '
                          'по совпавшему id — лайки чужие.'
                      : 'Режим Keys: kind в ключе — State привязан '
                          'к паре (тип, id).',
                  style: TextStyle(
                      fontSize: 12, color: Colors.blueGrey.shade700),
                ),
                if (_mode == _Mode.chats)
                  TextButton.icon(
                    onPressed: _shuffle,
                    icon: const Icon(Icons.shuffle, size: 18),
                    label: const Text('Перемешать чаты — стейт следует за id'),
                  ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}

// ============================================================
// Экран чата: составные ключи childOf + скролл через Keys.storage.
// ============================================================

class ChatScreen extends StatelessWidget {
  final int chatId;
  const ChatScreen({Key? key, required this.chatId}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Чат $chatId')),
      body: ListView.builder(
        // Скролл ленты тоже через фабрику: scope — осмысленное имя,
        // а не сырой id. Сюда же легко добавить префикс пользователя
        // при мультиаккаунте — менять придётся в одном месте.
        key: Keys.storage('chat.$chatId'),
        padding: const EdgeInsets.all(12),
        itemCount: 30,
        itemBuilder: (BuildContext context, int i) {
          final int messageId = i + 1;
          return _MessageRow(
            // Сообщение №5 чата №2 и №5 чата №7 — разные сущности,
            // хотя числовые id совпадают. childOf разводит их.
            key: Keys.childOf('msg', chatId, messageId),
            text: 'Сообщение $messageId в чате $chatId',
          );
        },
      ),
    );
  }
}

class _MessageRow extends StatefulWidget {
  final String text;
  const _MessageRow({Key? key, required this.text}) : super(key: key);

  @override
  State<_MessageRow> createState() => _MessageRowState();
}

class _MessageRowState extends State<_MessageRow> {
  bool _read = false;

  @override
  Widget build(BuildContext context) {
    return Container(
      margin: const EdgeInsets.only(bottom: 8),
      padding: const EdgeInsets.all(12),
      decoration: BoxDecoration(
        color: _read ? Colors.teal.shade50 : Colors.white,
        borderRadius: BorderRadius.circular(12),
        border: Border.all(color: Colors.teal.shade100),
      ),
      child: Row(
        children: <Widget>[
          Expanded(child: Text(widget.text)),
          TextButton(
            onPressed: () => setState(() => _read = true),
            child: Text(_read ? 'прочитано' : 'отметить'),
          ),
        ],
      ),
    );
  }
}
```
49. **Тестирование виджетов с использованием Keys:** Напишите виджет-тест, находящий кнопку оформления заказа по ее уникальному ключу: `find.byKey(const ValueKey('btn_checkout'))`.

<img width="329" height="718" alt="image" src="https://github.com/user-attachments/assets/19a90c78-453c-4acf-a1dd-6cf72b3a12f7" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: CartScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class CartItem {
  final String name;
  final double price;
  const CartItem(this.name, this.price);
}

class CartScreen extends StatefulWidget {
  const CartScreen({Key? key}) : super(key: key);

  @override
  State<CartScreen> createState() => _CartScreenState();
}

class _CartScreenState extends State<CartScreen> {
  // Тестовые данные: пустая и заполненная корзина.
  static const List<CartItem> _all = <CartItem>[
    CartItem('Кофе молотый', 850),
    CartItem('Фильтры для турки', 220),
    CartItem('Термокружка', 1290),
  ];

  final Set<int> _selected = <int>{0, 1, 2};
  bool _placing = false;

  double get _total {
    double sum = 0;
    for (int i = 0; i < _all.length; i++) {
      if (_selected.contains(i)) sum += _all[i].price;
    }
    return sum;
  }

  Future<void> _checkout() async {
    if (_selected.isEmpty) return;
    setState(() => _placing = true);
    // Имитация сетевого запроса, чтобы тест мог застать «оформление…».
    await Future<void>.delayed(const Duration(milliseconds: 500));
    if (!mounted) return;
    setState(() => _placing = false);
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(content: Text('Заказ на ${_total.round()} ₽ оформлен')),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Корзина')),
      body: Column(
        children: <Widget>[
          Expanded(
            child: ListView(
              children: <Widget>[
                for (int i = 0; i < _all.length; i++)
                  CheckboxListTile(
                    key: ValueKey<String>('cart_item_$i'),
                    value: _selected.contains(i),
                    title: Text(_all[i].name),
                    subtitle: Text('${_all[i].price.round()} ₽'),
                    onChanged: (bool? v) => setState(() {
                      v! ? _selected.add(i) : _selected.remove(i);
                    }),
                  ),
              ],
            ),
          ),
          Padding(
            padding: const EdgeInsets.all(12),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.stretch,
              children: <Widget>[
                Text(
                  'Итого: ${_total.round()} ₽',
                  style: const TextStyle(
                      fontSize: 18, fontWeight: FontWeight.w600),
                ),
                const SizedBox(height: 8),
                FilledButton(
                  // Уникальный ключ: тест ищет кнопку по нему,
                  // а не по тексту или типу виджета.
                  key: const ValueKey<String>('btn_checkout'),
                  onPressed:
                      _selected.isEmpty || _placing ? null : _checkout,
                  child: _placing
                      ? const SizedBox(
                          height: 20,
                          width: 20,
                          child: CircularProgressIndicator(
                              strokeWidth: 2, color: Colors.white),
                        )
                      : const Text('Оформить заказ'),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}
```
50. **Итоговый архитектурный модуль интерактивного конструктора дашборда:**
    - Экран с динамическим добавлением, удалением и перетаскиванием аналитических карточек (`ValueKey`).
    - Каждая карточка хранит собственное интерактивное состояние (период: день/неделя/месяц).
    - Возможность развернуть любую карточку на полный экран с помощью Reparenting (`GlobalKey`) без потери графика.
    - Независимое сохранение скролла при переключении между дашбордами через `PageStorageKey`.

<img width="332" height="720" alt="image" src="https://github.com/user-attachments/assets/9a5a5dc6-464e-49b1-9d59-191b901a3f7c" />
<img width="327" height="713" alt="image" src="https://github.com/user-attachments/assets/827a979e-84d8-4c8f-83b4-4e8913741200" />

```dart
import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: DashboardShell(),
      debugShowCheckedModeBanner: false,
    );
  }
}

// ============================================================
// Метрики и модель карточки
// ============================================================

class MetricType {
  final String name;
  final String unit;
  final MaterialColor color;
  final IconData icon;
  const MetricType(this.name, this.unit, this.color, this.icon);
}

const List<MetricType> kMetrics = <MetricType>[
  MetricType('Продажи', 'шт', Colors.teal, Icons.shopping_cart_outlined),
  MetricType('Трафик', 'визитов', Colors.indigo, Icons.trending_up),
  MetricType('Конверсия', '%', Colors.orange, Icons.percent),
  MetricType('Выручка', '₽', Colors.green, Icons.payments_outlined),
  MetricType('Возвраты', 'шт', Colors.red, Icons.undo),
  MetricType('Запасы', 'ед.', Colors.purple, Icons.inventory_2_outlined),
];

class CardModel {
  final int id;
  final MetricType type;
  const CardModel(this.id, this.type);
}

enum Period { day, week, month }

int _barCount(Period p) {
  if (p == Period.day) return 12;
  if (p == Period.week) return 7;
  return 4;
}

List<double> barsFor(int id, int seed, Period p) {
  return <double>[
    for (int i = 0; i < _barCount(p); i++)
      (25 + (id * 37 + i * 61 + p.index * 17 + seed * 29) % 70).toDouble(),
  ];
}

// ============================================================
// Карточка метрики: весь интерактивный стейт — внутри State.
// Период, выбранный столбец и счётчик обновлений переживают
// и перестановку в списке (ValueKey), и переезд на весь экран
// (GlobalKey-репарентинг).
// ============================================================

class MetricCard extends StatefulWidget {
  final CardModel model;
  final VoidCallback? onExpand;
  final VoidCallback? onRemove;
  const MetricCard({
    Key? key,
    required this.model,
    this.onExpand,
    this.onRemove,
  }) : super(key: key);

  @override
  State<MetricCard> createState() => _MetricCardState();
}

class _MetricCardState extends State<MetricCard> {
  Period _period = Period.week;
  int _selectedBar = -1;
  int _updates = 0;

  List<double> get _bars => barsFor(widget.model.id, _updates, _period);

  @override
  Widget build(BuildContext context) {
    final MetricType t = widget.model.type;
    final List<double> bars = _bars;
    final String selectedValue =
        _selectedBar >= 0 && _selectedBar < bars.length
            ? '${bars[_selectedBar].round()} ${t.unit}'
            : 'столбец не выбран';

    return Card(
      clipBehavior: Clip.antiAlias,
      child: Padding(
        padding: const EdgeInsets.fromLTRB(4, 4, 4, 8),
        child: Column(
          children: <Widget>[
            Padding(
              padding: const EdgeInsets.fromLTRB(8, 4, 4, 0),
              child: Row(
                children: <Widget>[
                  CircleAvatar(
                    radius: 16,
                    backgroundColor: t.color.shade100,
                    child: Icon(t.icon, size: 18, color: t.color.shade700),
                  ),
                  const SizedBox(width: 8),
                  Expanded(
                    child: Text(t.name,
                        style: const TextStyle(fontWeight: FontWeight.w600)),
                  ),
                  IconButton(
                    visualDensity: VisualDensity.compact,
                    tooltip: 'На весь экран',
                    icon: const Icon(Icons.open_in_full, size: 18),
                    onPressed: widget.onExpand,
                  ),
                  IconButton(
                    visualDensity: VisualDensity.compact,
                    tooltip: 'Удалить карточку',
                    icon: const Icon(Icons.delete_outline, size: 18),
                    onPressed: widget.onRemove,
                  ),
                  IconButton(
                    visualDensity: VisualDensity.compact,
                    tooltip: 'Обновить данные',
                    icon: const Icon(Icons.refresh, size: 18),
                    onPressed: () => setState(() => _updates++),
                  ),
                ],
              ),
            ),
            Padding(
              padding: const EdgeInsets.only(left: 16, bottom: 4),
              child: Align(
                alignment: Alignment.centerLeft,
                child: Text(
                  '№${widget.model.id} · обновлений: $_updates · выбрано: $selectedValue',
                  style: TextStyle(
                      fontSize: 12, color: Colors.blueGrey.shade600),
                ),
              ),
            ),
            Expanded(child: _chart(t, bars)),
            Padding(
              padding: const EdgeInsets.symmetric(horizontal: 8),
              child: SegmentedButton<Period>(
                segments: const <ButtonSegment<Period>>[
                  ButtonSegment<Period>(value: Period.day, label: Text('День')),
                  ButtonSegment<Period>(
                      value: Period.week, label: Text('Неделя')),
                  ButtonSegment<Period>(
                      value: Period.month, label: Text('Месяц')),
                ],
                selected: <Period>{_period},
                onSelectionChanged: (Set<Period> s) => setState(() {
                  _period = s.first;
                  _selectedBar = -1;
                }),
              ),
            ),
          ],
        ),
      ),
    );
  }

  Widget _chart(MetricType t, List<double> bars) {
    return Padding(
      padding: const EdgeInsets.fromLTRB(8, 8, 8, 8),
      child: LayoutBuilder(
        builder: (BuildContext context, BoxConstraints c) {
          return Row(
            crossAxisAlignment: CrossAxisAlignment.end,
            children: <Widget>[
              for (int i = 0; i < bars.length; i++)
                Expanded(
                  child: GestureDetector(
                    behavior: HitTestBehavior.opaque,
                    onTap: () => setState(() => _selectedBar = i),
                    child: Align(
                      alignment: Alignment.bottomCenter,
                      child: AnimatedContainer(
                        duration: const Duration(milliseconds: 300),
                        margin: const EdgeInsets.symmetric(horizontal: 2),
                        height: bars[i] / 100 * c.maxHeight,
                        decoration: BoxDecoration(
                          color: _selectedBar == i
                              ? t.color.shade600
                              : t.color.shade300,
                          borderRadius: const BorderRadius.vertical(
                              top: Radius.circular(4)),
                        ),
                      ),
                    ),
                  ),
                ),
            ],
          );
        },
      ),
    );
  }
}

// ============================================================
// Оболочка дашборда: две доски, добавление/удаление/перетаскивание,
// полноэкранный режим через репарентинг.
// ============================================================

class DashboardShell extends StatefulWidget {
  const DashboardShell({Key? key}) : super(key: key);

  @override
  State<DashboardShell> createState() => _DashboardShellState();
}

class _DashboardShellState extends State<DashboardShell> {
  int _tab = 0;
  int _nextId = 1;
  int? _expandedId;

  final Map<int, List<CardModel>> _boards = <int, List<CardModel>>{
    0: <CardModel>[],
    1: <CardModel>[],
  };

  // GlobalKey на карточку — один экземпляр, созданный в поле State,
  // не в build. При удалении карточки ключ уходит вместе с ней.
  final Map<int, GlobalKey> _cardKeys = <int, GlobalKey>{};

  static const List<String> _boardTitles = <String>[
    'Рабочий дашборд',
    'Финансы',
  ];

  @override
  void initState() {
    super.initState();
    _boards[0]!.addAll(<CardModel>[
      CardModel(_nextId++, kMetrics[0]),
      CardModel(_nextId++, kMetrics[1]),
      CardModel(_nextId++, kMetrics[3]),
    ]);
    _boards[1]!.addAll(<CardModel>[
      CardModel(_nextId++, kMetrics[3]),
      CardModel(_nextId++, kMetrics[5]),
    ]);
  }

  GlobalKey _keyFor(int id) => _cardKeys.putIfAbsent(id, () => GlobalKey());

  CardModel _modelById(int id) {
    for (final List<CardModel> list in _boards.values) {
      for (final CardModel c in list) {
        if (c.id == id) return c;
      }
    }
    throw StateError('нет карточки $id');
  }

  Future<void> _addCard() async {
    final MetricType? picked = await showModalBottomSheet<MetricType>(
      context: context,
      builder: (BuildContext context) => SafeArea(
        child: ListView(
          shrinkWrap: true,
          children: <Widget>[
            const Padding(
              padding: EdgeInsets.all(16),
              child: Text('Какую метрику добавить?'),
            ),
            for (final MetricType t in kMetrics)
              ListTile(
                leading: Icon(t.icon, color: t.color),
                title: Text(t.name),
                subtitle: Text('единицы: ${t.unit}'),
                onTap: () => Navigator.of(context).pop(t),
              ),
          ],
        ),
      ),
    );
    if (picked == null) return;
    setState(() => _boards[_tab]!.add(CardModel(_nextId++, picked)));
  }

  void _remove(int id) {
    setState(() {
      if (_expandedId == id) _expandedId = null;
      for (final List<CardModel> list in _boards.values) {
        list.removeWhere((CardModel c) => c.id == id);
      }
      _cardKeys.remove(id);
    });
  }

  void _reorder(int board, int oldIndex, int newIndex) {
    setState(() {
      // Классическая математика ReorderableListView: при движении вниз
      // целевой индекс сдвигается на единицу.
      if (newIndex > oldIndex) newIndex--;
      final List<CardModel> list = _boards[board]!;
      list.insert(newIndex, list.removeAt(oldIndex));
    });
  }

  // Точка сборки карточки: KeyedSubtree с GlobalKey даёт репарентинг,
  // ValueKey в сетке держит идентичность при перестановках.
  Widget _cardFor(CardModel c, {required bool fullscreen}) {
    return KeyedSubtree(
      key: _keyFor(c.id),
      child: MetricCard(
        model: c,
        onExpand:
            fullscreen ? null : () => setState(() => _expandedId = c.id),
        onRemove: fullscreen ? null : () => _remove(c.id),
      ),
    );
  }

  Widget _board(int board) {
    final List<CardModel> list = _boards[board]!;
    return Column(
      crossAxisAlignment: CrossAxisAlignment.stretch,
      children: <Widget>[
        Padding(
          padding: const EdgeInsets.fromLTRB(12, 8, 12, 4),
          child: Text(
            _boardTitles[board],
            style: const TextStyle(fontWeight: FontWeight.w600, fontSize: 15),
          ),
        ),
        Expanded(
          child: list.isEmpty
              ? Center(
                  child: Text(
                    'Пусто. Добавьте карточку через «+» в шапке.',
                    textAlign: TextAlign.center,
                    style: TextStyle(color: Colors.blueGrey.shade600),
                  ),
                )
              : ReorderableListView.builder(
                  // Скролл каждой доски — под своим PageStorageKey:
                  // офсеты двух дашбордов независимы друг от друга.
                  key: PageStorageKey<int>(board),
                  buildDefaultDragHandles: true,
                  padding: const EdgeInsets.fromLTRB(12, 4, 12, 12),
                  itemCount: list.length,
                  onReorder: (int o, int n) => _reorder(board, o, n),
                  itemBuilder: (BuildContext context, int i) {
                    final CardModel c = list[i];
                    if (_expandedId == c.id) {
                      // Карточка «уехала» на весь экран — на её месте
                      // заглушка: itemCount стабилен, индексы не плывут.
                      return const SizedBox.shrink(
                          key: ValueKey<String>('gap'));
                    }
                    return Padding(
                      key: ValueKey<int>(c.id),
                      padding: const EdgeInsets.only(bottom: 12),
                      child: SizedBox(
                        height: 240,
                        child: _cardFor(c, fullscreen: false),
                      ),
                    );
                  },
                ),
        ),
      ],
    );
  }

  @override
  Widget build(BuildContext context) {
    final CardModel? expanded =
        _expandedId == null ? null : _modelById(_expandedId!);

    return Scaffold(
      appBar: AppBar(
        title: const Text('Конструктор дашборда'),
        actions: <Widget>[
          IconButton(
            tooltip: 'Добавить карточку',
            icon: const Icon(Icons.add),
            onPressed: _addCard,
          ),
        ],
      ),
      body: Stack(
        children: <Widget>[
          // Обе доски смонтированы всегда (IndexedStack работает как
          // Offstage из демо с веб-вью): стейт карточек не умирает
          // при переключении вкладок.
          IndexedStack(index: _tab, children: <Widget>[
            _board(0),
            _board(1),
          ]),
          // Полноэкранный режим — оверлей в том же кадре, а НЕ диалог.
          // showDialog рождает отдельный маршрут, и GlobalKey-репарентинг
          // через границу маршрута не работает — помним урок с фильтрами.
          if (expanded != null)
            Positioned.fill(
              child: Material(
                color: Colors.black54,
                child: SafeArea(
                  child: Padding(
                    padding: const EdgeInsets.all(16),
                    child: Column(
                      children: <Widget>[
                        Row(
                          children: <Widget>[
                            const Icon(Icons.open_in_full,
                                color: Colors.white, size: 18),
                            const SizedBox(width: 8),
                            const Expanded(
                              child: Text(
                                'Полный экран — тот же Element по GlobalKey',
                                style: TextStyle(color: Colors.white),
                              ),
                            ),
                            IconButton(
                              icon: const Icon(Icons.close,
                                  color: Colors.white),
                              tooltip: 'Вернуть карточку',
                              onPressed: () =>
                                  setState(() => _expandedId = null),
                            ),
                          ],
                        ),
                        const SizedBox(height: 8),
                        Expanded(
                          child: ClipRRect(
                            borderRadius: BorderRadius.circular(16),
                            child: _cardFor(expanded, fullscreen: true),
                          ),
                        ),
                      ],
                    ),
                  ),
                ),
              ),
            ),
        ],
      ),
      bottomNavigationBar: BottomNavigationBar(
        currentIndex: _tab,
        type: BottomNavigationBarType.fixed,
        onTap: (int i) => setState(() {
          _tab = i;
          // Репарентинг по GlobalKey валиден только внутри одного кадра:
          // при смене вкладки полноэкранную карточку закрываем.
          _expandedId = null;
        }),
        items: const <BottomNavigationBarItem>[
          BottomNavigationBarItem(icon: Icon(Icons.dashboard), label: 'Рабочий'),
          BottomNavigationBarItem(icon: Icon(Icons.savings), label: 'Финансы'),
        ],
      ),
    );
  }
}

```

---
