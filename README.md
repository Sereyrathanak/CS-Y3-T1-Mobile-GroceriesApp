


# Groceries App

A small Flutter app to view, add and remove grocery items.
W11 Practice – Validation & CRUD operations.

## Features

- **View** groceries in a list. Each tile shows a colored square for its category and the quantity.
- **Add** a grocery with a form in a modal bottom sheet:
  - Name: at least 5 characters and must contain "ronan".
  - Quantity: digits only, between 5 and 10.
  - Category: picked from a dropdown that shows each category's color and label.
  - The **Create** button stays disabled until the form is valid.
- **Remove** a grocery by swiping its tile left or right.

## Project structure

```
lib/
 ├── main.dart                   → creates the service and launches the app
 ├── models/
 │    └── grocery.dart           → Grocery class + GroceryCategory enum
 ├── service/
 │    └── grocery_service.dart   → stores the list of groceries (add / remove)
 └── ui/grocery/
      ├── grocery_screen.dart    → main screen: the list + the "+" button
      ├── grocery_tile.dart      → displays one grocery in the list
      └── grocery_form.dart      → the form to create a new grocery
```

## How it works

- `GroceryScreen` opens `GroceryForm` with `showModalBottomSheet<Grocery>` and waits for the result.
- The form returns the new grocery with `Navigator.pop(context, newGrocery)`. On Cancel, the result is `null`.
- The screen adds the grocery through `GroceryService` and refreshes with `setState`.
- Each tile is wrapped in a `Dismissible` keyed by `grocery.id`. On swipe, the screen calls `GroceryService.removeGrocery`.



# Project Setup

### 1. Install dependencies

Execute the following command:

```bash
flutter pub get
```

This command downloads and installs all dependencies declared in `pubspec.yaml`.

### 2. Run app

Once both steps are completed, run the app, select chrome as exampleofr the device

```bash
flutter run
```

Make sure that a Web browser (Chrome or Edge) is available as a target device.

**Important:** Execute these commands from the root directory of your Flutter project.