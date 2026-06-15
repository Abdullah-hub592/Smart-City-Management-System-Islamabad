# 🏙️ Smart City Management System – Islamabad

## 📌 Project Overview
- Comprehensive Smart City Management System for Islamabad
- Built in C++ using custom data structures
- Manages interconnected urban modules

---

## 🧩 Modules
- 🚍 Transport – Bus route management and passenger services
- 🎓 Education – School hierarchy and student management
- 🏥 Medical – Hospital management and emergency services
- 🛍️ Commercial – Mall and shopping management
- 🏢 Public Facilities – Government facilities management
- 🏘️ Housing/Population – Residential and demographic management
- 🗺️ City Graph – Central network with shortest path system

---

## ✨ Features
- 10 Custom Data Structures:
  - Linked List
  - Stack
  - Queue
  - Graph
  - Hash Table
  - Heap
  - N-ary Tree
  - B-Tree
- 📍 Real geographic data for Islamabad sectors
- 🚦 Dijkstra’s algorithm for shortest path finding
- 🚨 Emergency system with priority-based hospital allocation
- 🌳 Hierarchical display using B-Tree
- 🔗 Fully integrated modules

---


## ⚙️ Installation & Setup

-  Verify files exist
  - main.cpp
  - Data_Structures.h
  - CityEntities.h
  - MainCityGraph.h
  - TransportModule.h
  - Education.h
  - Medical.h
  - Mall.h
  - Public_Facilities.h
  - SectorCoordinateSystem.h
  - IslamabadHierarchy.h
  - Population.h


## 🏗️ Project Structure

### Core Components
- Source1.cpp → Main program/menu system
- Data_Structures.h → Custom data structures
- CityEntities.h → Common structs and types
- MainCityGraph.h → Central graph + Dijkstra algorithm

---

### Modules
- TransportModule.h → Bus stops and routes
- Education.h → Schools, students, faculty
- Medical.h → Hospitals, patients, emergencies
- Mall.h → Shopping system & inventory
- Public_Facilities.h → Government facilities
- Population.h → Housing & demographics

---

### Utilities
- SectorCoordinateSystem.h → Islamabad coordinates system
- IslamabadHierarchy.h → B-Tree hierarchical display

---

## 🧠 Module Descriptions

### 🚍 Transport Module
- Bus stop registration
- Route creation
- Passenger queue (FIFO)
- Shortest route finding

### 🎓 Education Module
- School registration
- Department hierarchy
- Class management
- Student enrollment
- Faculty assignment

### 🏥 Medical Module
- Hospital registration
- Emergency bed allocation (Max Heap priority)
- Doctor management
- Patient admission/discharge

### 🛍️ Commercial Module
- Mall and store management
- Product inventory system
- Shopping cart system
- Multi-filter search

### 🏢 Public Facilities Module
- Government facility registration
- Facility classification
- Location tracking

### 🏘️ Population Module
- Sector → Street → House hierarchy
- Citizen registration (CNIC-based)
- Family tree management
- Population statistics

---

## 🗺️ City Graph System
- Central graph connecting all modules
- Dijkstra’s shortest path algorithm
- Auto node connection system
- Sector validation and mapping

---

## 🚀 Usage Guide

### Main Menu Options
- Transport Module
- Education Module
- Medical Module
- Commercial Module
- Public Facilities Module
- Population Module
- Display City Graph
- Find Shortest Path
- Display Hierarchy (B-Tree)
- Exit

---

## 🚀 Quick Start Examples

### 🚍 Transport Module
- Load default bus stops
- Register bus
- Create routes
- Find shortest path between stops

### 🏥 Medical Module
- Register hospital
- Add emergency beds
- System selects best hospital automatically

### 🎓 Education Module
- Create school
- Add departments
- Add classes
- Enroll students

---

## 🧭 Shortest Path System
- Select “Find Shortest Path”
- Enter source node ID
- Enter destination node ID
- System displays:
  - Shortest distance
  - Full path
  - Intermediate nodes

---

## 🌳 Hierarchy Display
- Shows:
  - Sector → Module → Entity structure

---

## 📊 Data Structures Summary
- Linked List → Routes and nodes (O(1))
- Stack → Route history (O(1))
- Queue → Passenger system (O(1))
- Graph → City network (Dijkstra O((V+E)logV))
- Hash Table → Fast lookup (O(1) avg)
- Heap → Emergency priority (O(log n))
- N-ary Tree → School hierarchy (O(n))
- B-Tree → City hierarchy (O(log n))

---

## 📈 Performance
- Hash table lookup → < 1 ms
- Dijkstra (100 nodes) → ~5 ms
- B-Tree insert → < 1 ms

---

## 📚 Learning Outcomes
- Custom data structure implementation
- Graph algorithms (Dijkstra)
- Tree structures (B-Tree, N-ary)
- Hashing techniques
- Priority queue systems
- Modular system design
- Real-world simulation development

---

## 👨‍💻 Project Info
- Course: Data Structures & Algorithms
- Language: C++ (No STL used)
- Focus: Smart City simulation system

---

⭐ If you like this project, give it a star!
