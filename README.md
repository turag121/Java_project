# Online Shopping Store – Java Swing

A desktop-based online shopping application developed using **Java Swing**. The application allows customers to create accounts, log in, browse product categories, manage shopping carts, and proceed through a payment interface. It also includes an admin panel for viewing registered users.

The application uses **text-file-based storage** to manage user information and product prices without requiring a database.

## Features

- **User Authentication:** User registration, login, profile management, and account deletion.
- **Password Recovery:** Reset passwords using a user ID and a security question.
- **Product Categories:** Browse products across eight categories:
  - Grocery
  - Vegetables
  - Medicine
  - Bakery
  - Cosmetics
  - Meat
  - Fish
  - Health
- **Shopping Cart:** Add or remove products and view the purchase total.
- **Payment Interface:** Enter cardholder information and proceed through the payment screen.
- **Admin Panel:** Admin login and a table displaying registered users.
- **File-Based Storage:** Store user information in `user.txt` and product prices in `price.txt`.

## Application Workflow

```text
Start
  |
  v
Login Screen
  |
  +---- Sign Up ------> Registration
  |
  +---- Forgot Password
  |
  +---- Admin Login --> User Management
  |
  +---- Customer Login
             |
             v
          Profile
             |
       +-----+------+
       |            |
      Shop        My Info
       |            |
   Categories   Profile Details
       |
   Product Pages
       |
   Shopping Cart
       |
   Payment Screen
```

## How to Use

1. **Launch the application:** Run the `Start` class to open the login window.
2. **Register:** Create a new account by providing the required personal information and security answer.
3. **Log in:** Enter your user ID and password to access your profile.
4. **Browse products:** Select from eight available product categories.
5. **Manage cart:** Add or remove products and view the total purchase amount.
6. **Payment interface:** Enter the requested card information and proceed through the payment screen.
7. **Manage profile:** View account information, log out, or delete the account.
8. **Recover password:** Use your user ID and security answer to reset your password.
9. **Admin access:** Log in as an administrator to view registered users.

## Data Storage

The application uses local text files instead of a database:

| File | Purpose |
|---|---|
| `user.txt` | Stores registered user information |
| `price.txt` | Stores product prices and related information |

## Technologies Used

- **Programming Language:** Java
- **GUI Framework:** Java Swing
- **Data Storage:** File Handling (Text Files)
- **Development Concepts:** Object-Oriented Programming, Event Handling, GUI Development

## Project Purpose

This project demonstrates the development of a desktop shopping application using Java Swing, focusing on graphical user interfaces, user authentication, event-driven programming, file handling, and basic e-commerce workflows.

**Note:** The payment screen is a demonstration interface; it does not establish that real payment processing is integrated.
