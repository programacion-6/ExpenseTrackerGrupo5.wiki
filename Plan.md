# Plan

---

## Technologies and Tools:

- .NET
- C#
- PostgreSQL
- Dapper
- Docker
- JWT
- MailKit
- Ethereal (SMTP server)
- BCrypt
- FluentValidation
- AutoMapper

- Trello
- Git
- Github

---

## Project Milestones
### [Click here to go to Trello](https://trello.com/b/cdZUiW3A/expensetrackergrupo5)

## Phase 1 - Setup:

### Objectives:

- **Establish project architecture**: Ensure a solid setup for the application, focusing on separation of concerns and scalability.
- **Prepare the database infrastructure**: Set up the database to support CRUD operations and allow for smooth migrations.
- **Initial development environment setup**: Dockerize the database for consistent local development and future deployment.

### Tasks:

#### Project Setup:

- Repository initialization
- Create the ASP.NET Core project with an API template.

#### Domain Models and Signatures:

- Define the domain models for User, Expense, Income, Budget, and Goal.
- Create the interfaces for the repositories using good practices.

#### Database Setup:

- Configure Docker for the database.
- Configure database migrations for table creation.
- Add Dapper for database integration.

---

## Phase 2 - User Authentication:

### Objectives:

- Implement a secure user authentication system using JWT tokens for authorization.
- Ensure proper validation, encryption, and secure management of user credentials.

### Tasks:

#### Authorization and Security:

- JWT configuration
- Service to manage JWT
- Handle Authorization

#### User Registration and Authentication:

- Implement user registration with data validation and password encryption (using hashing).
- Implement user login with JWT tokens for authentication.

---

## Phase 3 - Expense and Income CRUD Operations:

### Objectives:

- Provide users with the ability to manage (create, read, update, delete) their income and expense data.
- Enable flexible filtering options to retrieve expense and income records based on user-defined criteria.

### Tasks:

#### Expenses and Income Operations:

- Implement CRUD for Expenses and Income:
  - Add, read, update, and delete records.
  - Read operation with filters

---

## Phase 4 - Budgeting, Goals and Recurrent Expenses:

### Objectives:

- Allow users to manage their monthly budgets, set savings goals, and handle recurring expenses efficiently.
- Provide real-time alerts to users for goal milestones and budget limits.

### Tasks:

#### User Notifications:

- Implement automatic notifications via email or in-app messages for goal milestones and budget alerts.

#### Budgeting and Alerts:

- Implement logic to allow users to set a monthly budget.
- Implement alerts when the user is close to exceeding the budget (e.g., at 80% of the budget).
- Logic for tracking of monthly budget.
- Logic for reverse tracking of monthly budget.

#### Savings Goals:

- Allow users to create savings goals with a monetary target and a deadline.
- Implement progress tracking towards savings goals with automatic notifications upon reaching milestones.
- Logic for tracking active goals.
- Logic for reverse active goals.

#### Recurring Expenses:

- Add support for recurring expenses that are automatically added each month (e.g., rent, subscriptions).

---

## Phase 5 - Reports and Insights

### Objectives:

- Generate meaningful reports and insights for users to understand their financial behavior and improve decision-making.
- Provide users with both standard and customizable options for categorizing their expenses.

### Tasks:

#### Monthly Summaries:

- Generate monthly summaries showing total income, total expenses, and remaining budget.

#### Expense Categories:

- Implement the use of default categories and the ability for users to create custom categories.

#### Expense Insights:

- Provide advanced reports that show spending patterns, such as highest spending category and most expensive month.

## Phase 6 - Final Enhancements:

### Objectives:

- Finalize user experience by adding profile management, password reset features, and currency conversion functionality.
- Ensure that the API is fully documented and Dockerized for easy deployment.

#### Password Reset and Profile Management:

- Functionality to reset passwords via email.
- Allow users to edit their profile (name, email, password).

#### Currency Conversion (Optional):

- Implement logic to convert expenses in different currencies to the user's preferred currency using currency conversion services.

#### Dockerization and documentation:

- API dockerization
- Add API image to Docker compose (optional)
