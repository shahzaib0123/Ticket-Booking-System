# 🎬 Cinema Ticket Booking System

A Python-based cinema seat booking system that uses a self-balancing **AVL Tree** as its core data structure for efficient seat management. Implemented from scratch without any external libraries.

---

## ✨ Features

- **Seat booking** — book any available seat in O(log n) time
- **Seat cancellation** — cancel a booked seat and return it to availability
- **Availability lookup** — view all available seats in sorted order
- **Movie times** — display current show timings
- **AVL Tree** — self-balancing BST ensures operations stay efficient regardless of booking order

---

## 🧠 Data Structure

The system uses a custom **AVL Tree** implementation for seat management:

| Operation | Time Complexity |
|-----------|----------------|
| Book a seat | O(log n) |
| Cancel a seat | O(log n) |
| Search a seat | O(log n) |
| Show available seats | O(n) |

The AVL Tree automatically rebalances after every insert and delete using left, right, left-right, and right-left rotations — keeping the tree height minimal at all times.

---

## 🛠️ Tech Stack

- **Python** — entire implementation
- **Jupyter Notebook** — development and demonstration environment
- No external libraries used

---

## 📁 Project Structure

```
cinema-ticket-booking/
│
├── Project.ipynb    ← Full implementation and demo
└── README.md
```

---

## 🚀 How to Run

### Option 1: Jupyter Notebook
```bash
jupyter notebook Project.ipynb
```
Run the single cell — the interactive menu will appear in the output.

### Option 2: Convert to Python script
Copy the code from the notebook cell into a `.py` file and run:
```bash
python cinema_booking.py
```

---

## 💻 Usage

```
--- Cinema Ticket Booking System ---
1. Book a seat
2. Cancel a seat
3. Show available seats
4. Show movie times
5. Exit

Enter your choice: 1
Enter seat number to book: 7
Seat 7 booked successfully!
```

---

## ⚙️ How It Works

1. On startup, seats 1–20 are inserted into the AVL Tree
2. **Booking** — searches the tree for the seat; if found, deletes it (seat no longer available)
3. **Cancellation** — inserts the seat back into the tree (seat becomes available again)
4. **Display** — inorder traversal of the tree returns seats in ascending sorted order
5. After every insert/delete, the tree rebalances automatically using rotation logic

---

## 📦 Requirements

- Python 3.8+
- Jupyter Notebook (for `.ipynb` execution)
