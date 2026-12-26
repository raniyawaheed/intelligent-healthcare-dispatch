# Intelligent Healthcare Decision Support and Emergency Dispatch System

A C++ and SFML 3.0.2 desktop simulation that manages emergency triage, ICU bed availability, shortest-path ambulance routing, and patient records without using C++ STL containers.

## Features
- Interactive city map with live ambulance animation and shortest-path highlighting
- Priority triage queue ordered by severity and arrival order
- Dynamic hospital ICU bed tracking with automatic 30-second bed release
- Quick lookup of patients by ID (`[F]`), mass casualty events (`[X]`), and treated history (`[H]`)
- Symptom Trigger Panel for live emergency simulation

## Data Structures Used (No STL)
- **Max-Heap (`include/MaxHeap.h`):** Ranks waiting patients by severity with `arrivalOrder` tie-breaking.
- **AVL Tree (`include/AVLTree.h`):** Tracks hospitals and supports range queries (`beds >= minBeds`).
- **Weighted Undirected Graph + Dijkstra (`include/Graph.h`):** Models the road network (38 nodes including 14 hospitals and 24 junctions, 60 roads) and computes shortest routes.
- **Hash Table (`include/HashTable.h`):** Separate chaining (29 buckets) for average O(1) patient lookup by ID.
- **Doubly Linked List (`include/DoublyLinkedList.h`):** Stores route waypoint node IDs and treated patient history (newest-first via `tail`/`prev`).

## How to Run (macOS with Homebrew SFML)
```bash
g++ -std=c++17 -Wall -Wextra -Iinclude -Isrc -I/opt/homebrew/include src/main.cpp -L/opt/homebrew/lib -lsfml-graphics -lsfml-audio -lsfml-window -lsfml-system -Wl,-rpath,/opt/homebrew/lib -o EmergencyDispatch && ./EmergencyDispatch