# Python Fundamentals – Mini Projects

This repository contains a collection of Python mini-projects completed as part of the **Software Design and Development** module, 
focusing on variables, operators, conditionals, and basic data structures.

## Projects

### 1. Inventory Management
- Track product name, stock, and price
- Calculate total inventory value
- Update stock levels after new shipments
- Check purchase availability with logical operators

### 2. Employee Management & Operators
- Manage employee details (name, ID, salary, status, departments)
- Use assignment operators to update salaries
- Compare variables with identity operators
- Check department membership
- Convert codes to binary and apply bitwise operations
- Display formatted employee information

### 3. Student Grades Manager
- Store initial student names and grades using dictionaries
- Add new students and grades dynamically via user input
- Display all students and their grades in a clean format

### 4. Employee Salaries Manager
- Input multiple salaries at once (quick entry)
- Collect employee names and salaries with a loop
- Display results in a formatted table with aligned columns

### 5. Membership Discounts
- Prompt customer for name and membership level
- Map membership levels to discounts:
  - Non-member: 0%
  - Bronze: 40%
  - Silver: 50%
  - Gold: 60%
  - Platinum: 70%
- Display the customer’s discount eligibility

### 6. Email Domain Check
- Prompt the user for their email address
- Convert email to lowercase for case-insensitivity
- Check the email domain against a list of approved domains
- If the domain is not approved, prompt again until a valid email is entered

### 7. Employee Bonus Eligibility
- Read employee details from a CSV file
- Check if performance is "Excellent" or "Good"
- Check if years of service are at least 3
- Print whether each employee is eligible for a bonus

### 8. Weather Clothing Recommendations
- Read daily weather data from a CSV file
- Check the temperature for each day
- Recommend clothing based on temperature ranges:
  - Below 10°C: Heavy coat
  - 10–19°C: Light jacket
  - 20–29°C: T-shirt
  - 30°C or above: Shorts and a t-shirt

### 9. Student Exam Results Processing
- Read student names and marks from a CSV file
- Stop processing if a mark of 0 is found
- Mark below 50: Student failed
- Mark 50 or above: Student passed
- Mark above 90: Student achieved an excellent result
- Save all results to an output text file

### 10. Banking System (ATM)
- Start with an initial balance of £1000
- Display a menu with banking options
- Check account balance
- Deposit money (with validation)
- Withdraw money (with balance checks)
- Exit the system
- Loop until the user chooses to exit

### 11. Grocery Inventory Processing
- Read inventory data from a text file
- Skip items with zero quantity (`continue`)
- Print processing message for valid items
- Use `pass` as a placeholder for grapes
- Stop processing with `break` when encountering oranges

### 12. Student Grades Processing
- Read student names and marks in three subjects from a CSV file
- Use while loops to calculate average marks
- Assign grades based on average:
  - 1st: 70 and above
  - 2:1: 60–69
  - 2:2: 50–59
  - 3rd: 40–49
  - Fail: below 40
- Display results in a neatly formatted table

### 13. Stock Price Categorization
- Categorize stock prices into five ranges: Very low, Low, Medium, High, and Very high
- Use conditional logic to classify prices
- Display formatted output with aligned columns

### 14. Employee Salary Categorization
- Categorize employees by department and salary range
- Group results by department
- Print structured table output for clear comparison

### 15. Library Book Sale Summary
- Read book records (Title, Genre, Price) from a CSV file
- Calculate total value of books per genre
- Apply a 10% discount to genres with totals > £20.00
- Display a formatted table with totals before/after discount and a message

### 16. Fibonacci Investment Projection
- Compute the nth Fibonacci number (recursive)
- Measure execution time with a decorator (rounded to 3 decimal places)
- Validate user input (positive integer)
- Calculate projected return as Fibonacci(n) × £1000