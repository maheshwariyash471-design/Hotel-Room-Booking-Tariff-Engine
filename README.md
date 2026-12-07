# Hotel-Room-Booking-Tariff-Engine
# 🏨 Smart Hotel Room Booking & Tariff Engine

## 📌 Project Overview

The **Smart Hotel Room Booking & Tariff Engine** is a console-based application developed using C++. It helps manage hotel room bookings, room availability, tariff calculation, and customer checkout.

The project uses Object-Oriented Programming (OOP) concepts such as inheritance, polymorphism, encapsulation, constructors, and exception handling.

It also stores booking details in a text file named `bookings.txt`.

## 🎯 Objectives

- Manage different types of hotel rooms.
- Check room availability.
- Book rooms for guests.
- Calculate room charges according to the number of days.
- Generate final invoices with 18% GST.
- Store booking information in a file.
- Handle invalid inputs and booking errors.

## ⚙️ Technologies Used

- **Programming Language:** C++
- **Compiler:** GCC / G++
- **IDE:** Visual Studio Code
- **File Handling:** fstream
- **Concepts:** Object-Oriented Programming

## 🏗️ Project Structure

The project contains the following classes:

| Class | Description |
|---|---|
| Room | Base class for normal rooms |
| ACRoom | Inherits Room and adds power charges |
| SuiteRoom | Inherits ACRoom and adds lounge and butler charges |
| Guest | Stores guest name and booking days |
| Hotel | Manages rooms, booking and checkout |

## 🏨 Room Categories

The system provides three types of rooms:

| Room Type | Room Numbers | Charges Per Day |
|---|---|---:|
| Normal Room | 101, 102 | ₹1,000 |
| AC Room | 201, 202 | ₹1,700 |
| Suite Room | 301, 302 | ₹4,000 |

## ✨ Main Features

### 1. Show Room Availability
Displays all rooms with their room number, type, daily tariff, and availability status.

### 2. Book a Room
- Takes guest name.
- Takes room number.
- Takes number of days.
- Checks room availability.
- Calculates the total booking amount.
- Saves booking details in `bookings.txt`.

### 3. Checkout & Generate Invoice
- Calculates room charges.
- Adds 18% GST.
- Displays the final bill.
- Releases the room for the next booking.

### 4. Exception Handling
Handles errors such as:
- Invalid room number.
- Already booked room.
- Room not booked.
- Invalid guest details.
- Invalid number of days.
- Unable to open booking file.

## 🧠 OOP Concepts Used

**1. Inheritance:**  
ACRoom inherits from Room, and SuiteRoom inherits from ACRoom.

**2. Polymorphism:**  
Virtual functions `tariff()` and `getType()` are overridden to calculate charges and display room types differently.

**3. Encapsulation:**  
Room-related data is protected or private and accessed through class functions.

**4. Constructor:**  
Constructors initialize room details and guest information.

**5. Exception Handling:**  
`try`, `catch`, and `throw` are used to handle runtime errors.

**6. File Handling:**  
The `fstream` library stores booking information permanently in `bookings.txt`.

## 💰 Tariff Calculation

- Normal Room = ₹1,000 × Days
- AC Room = (₹1,500 + ₹200) × Days
- Suite Room = (₹2,500 + ₹300 + ₹500 + ₹700) × Days

**Final Bill Calculation:**

GST = Room Charges × 18%

Total Bill = Room Charges + GST

## 🚀 How to Run the Project

### Step 1: Install a C++ Compiler
Install GCC/G++ compiler on your computer.

### Step 2: Open VS Code
Open your project folder in Visual Studio Code.

### Step 3: Create a C++ File
Save your source code as:

`hotel.cpp`

### Step 4: Open Terminal
Open the VS Code terminal and execute:

```bash
g++ hotel.cpp -o hotel
```

### Step 5: Run the Program

For Windows:

```bash
.\hotel.exe
```

## 📂 Files Generated

- `hotel.cpp` – Main C++ source code.
- `bookings.txt` – Stores booking information automatically when a room is booked.

## 🔮 Future Improvements

- Add guest contact details.
- Add an admin login system.
- Add room search and filtering.
- Store booking history in a database.
- Add automatic checkout date tracking.
- Develop a graphical user interface (GUI).

## 👨‍💻 Conclusion

The Smart Hotel Room Booking & Tariff Engine is a simple hotel management application developed using C++. It demonstrates practical implementation of OOP concepts, file handling, tariff calculation, and exception handling.

This project helps understand how C++ programming concepts can be used to develop a real-world hotel booking system.

---
**Project Name:** Smart Hotel Room Booking & Tariff Engine  
**Language:** C++  
**Project Type:** Console-Based Application
