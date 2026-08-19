# Bloc Counter Demo (Flutter)

A minimal counter app built with Flutter, created to learn the fundamentals of state management using the `flutter_bloc` package — specifically **Cubit**.

## Purpose

This project exists purely as a learning exercise to understand how Bloc/Cubit works, separate from `setState`. It intentionally keeps the UI as simple as possible (a number and two buttons) so the focus stays entirely on the state management pattern itself.

## What it does

- Displays a count, starting at `0`
- A `+` button increments the count
- A `-` button decrements the count
- The UI has **no internal mutable state** of its own — the entire count lives inside a `Cubit`, and the screen simply reacts to it

## Concepts practiced

- **`Cubit<T>`** — a class that holds a single piece of state and exposes methods to change it
- **`emit()`** — how a Cubit replaces its state and notifies listeners
- **`BlocProvider`** — makes a Cubit available to the widget tree
- **`BlocBuilder`** — rebuilds part of the UI whenever the Cubit emits a new state
- **`context.read<T>()`** — triggers a Cubit method from a widget, without rebuilding
- Keeping business logic (`CounterCubit`) completely separate from UI code (`main.dart`)

## Project structure

```
lib/
  counter_cubit.dart   # The Cubit — holds the count, exposes increment()/decrement()
  main.dart             # UI — BlocProvider, BlocBuilder, and the buttons
```

## Tech Stack

- Flutter / Dart
- [`flutter_bloc`](https://pub.dev/packages/flutter_bloc)

## Getting Started

1. Clone the repository
   ```bash
   git clone https://github.com/yourusername/bloc-counter-demo.git
   cd bloc-counter-demo
   ```
2. Install dependencies
   ```bash
   flutter pub get
   ```
3. Run the app
   ```bash
   flutter run
   ```

## Why a counter?

A counter is intentionally trivial — it removes every distraction (forms, navigation, validation) so the Bloc/Cubit mechanics (state, emit, provider, builder) can be understood in isolation before applying the pattern to a real feature.

## Next Steps

This project was the first step in learning Bloc/Cubit before applying the same pattern to a full to-do app with add/edit/delete/filter functionality.