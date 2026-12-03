# Recycling Tracker

A simple, command-line Python program that helps teams or groups track their weekly recycling weights, set collection goals, and monitor their progress over time.

## What This Program Does

When you run the program, it gives you an interactive numbered menu where you can:

1. **Set Group Targets:** Assign a recycling weight goal (in kilograms) to each group or team.

2. **Log Collections:** Record individual recycling entries with a unique Collection ID, group name, material type (e.g., paper, plastic), weight in kg, and the week number (`1`–`52`).

3. **Edit & Delete Entries:** Update existing collection records or remove them using their Collection ID.

4. **Search Records:** Quickly look up past entries by ID, group name, or material type (or press Enter to list everything).

5. **View Progress & Rankings:** Calculate total weights across any range of weeks, see which group is in the lead (including ties), view totals by material, and check how close each group is to hitting their target percentage.

6. **Compare Two Weeks:** Compare recycling performance between any two weeks to see exact increases or decreases in kilograms.

## Key Features & Design

* **Exact Weight Math:** Uses Python's `Decimal` module instead of standard floating-point numbers to prevent tiny rounding errors when adding up kilograms.

* **Built-in Input Protection:** Automatically checks that weights are positive numbers, weeks are whole numbers between `1` and `52`, and every Collection ID is unique so invalid entries won't crash the program.

* **Clean Text Formatting:** Automatically trims extra spaces and converts group/material names to lowercase so entries like `"Paper"` and `"paper"` are grouped together accurately.