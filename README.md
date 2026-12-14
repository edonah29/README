# README

# Restaurant Reservation System

A Java console application for managing restaurant table reservations.

## Features

- Register customers and validate their details.
- Add and view restaurant tables.
- Create reservations for a customer, date, time and party size.
- Check table capacity and time conflicts before confirming a reservation.
- View and search reservations.
- Cancel reservations.
- Reschedule active reservations.
- Keep the business rules in model classes instead of the console menu.

## Classes

- `Customer`: stores a customer's ID, name and phone number.
- `DiningTable`: stores a table number and its seating capacity.
- `Reservation`: connects a customer to a table, date, time and party size.
- `Restaurant`: stores the collections and applies reservation rules.
- `RestaurantConsole`: displays the menu and reads user input.
- `Main`: creates sample tables and starts the console.

## Requirements

- Java 17 or later.
- No external libraries are required.

## Run

From the project folder:

```bash
javac src/*.java
java -cp src Main
```

## Reservation rules

- Customer IDs and table numbers must be positive.
- Customer names and phone numbers are validated.
- Party size must fit the selected table.
- Reservations cannot be made in the past.
- Reservation times must be between 10:00 and 22:00.
- A table is blocked for two hours per reservation.
- A cancelled reservation no longer blocks its table.

## Suggested team contribution

Each member should implement, review and explain their own part, then commit their work to the shared GitHub repository.

1. `Customer.java` — customer information and validation.
2. `DiningTable.java` — table information and capacity validation.
3. `Reservation.java` — reservation data, cancellation and rescheduling.
4. `Restaurant.java` — customer/table/reservation collections and booking rules.

All members should also understand the console flow and contribute to testing, README updates and the class diagram. Each member must make their own Git commits using their own GitHub account.

## Class diagram

See `CLASS_DIAGRAM.md`.


