# Product Catalogue Management System – C++ & Qt

A C++ application for managing a product catalogue, featuring an abstract class hierarchy and a Qt-based graphical interface. Developed as part of an academic software engineering course at Université Laval.

---

## Overview

The system models a retail product catalogue using object-oriented design:

- `Produit` — abstract base class representing a generic product
- `Vetement` and `Electronique` — concrete subclasses inheriting from `Produit`
- `Catalogue` — composition class managing a vector of smart pointers to `Produit` objects

Making `Produit` abstract enforces that only typed products (clothing or electronics) can be instantiated, which reflects a realistic catalogue model.

---

## Tech Stack

- **Language:** C++
- **GUI Framework:** Qt 5 (Widgets)
- **Build System:** GNU Make + qmake (NetBeans-generated)
- **Testing:** Google Test (GTest)
- **IDE:** NetBeans (Linux)
- **Compiler:** g++

---

## Project Structure

```
TP3Sources/       - Core library: Produit, Vetement, Electronique, Catalogue classes + unit tests
TP3Gui/           - Qt GUI application (add/remove products visually)
TP3Principal/     - Console entry point using the core library
```

---

## How to Build (Linux)

This project was developed on Linux using NetBeans. The recommended approach is to open each sub-project in NetBeans and use **Clean and Build**. The build order must be respected:

### Step 1 — Build the core library (TP3Sources)

```bash
cd TP3Sources
make
```

This produces `TP3Sources/dist/Debug/GNU-Linux/libtp3sources.a`.

### Step 2 — Build the Qt GUI (TP3Gui)

```bash
cd TP3Gui
qmake nbproject/qt-Debug.pro
make
```

This produces `TP3Gui/dist/Debug/GNU-Linux/TP3Gui`.

### Step 3 — Run the GUI

```bash
./TP3Gui/dist/Debug/GNU-Linux/TP3Gui
```

### Running Unit Tests

Tests are located in `TP3Sources/tests/` and use Google Test. Build them through NetBeans or by adding `-lgtest_main -lgtest -lpthread` when compiling the test files against the core library.

---

## Key Design Decisions

- `Produit` is abstract to prevent instantiation of generic products with no concrete type
- `Catalogue` uses `std::vector<std::shared_ptr<Produit>>` for automatic memory management
- The GUI (Qt) and the core logic (TP3Sources) are separated into independent build targets, keeping concerns isolated
