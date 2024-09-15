# Plan
---
## Technologies and Tools:
* .NET
* C#
* PostgreSQL
* Dapper
* Docker
* JWT

* Trello
* Git
* Github
---
## Project Milestones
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
- Define service contracts and initial business logic.

#### Database and Repository Setup:
- Configure Docker for the database.
- Configure database migrations for table creation.
- Add Dapper for database integration.

---

## Phase 2 - User Authentication:

### Objectives:
- **Secure user access**: Implement a secure and scalable authentication system to manage user identities and protect API endpoints.
- **Allow profile management**: Enable users to update key profile information in a secure way.

### Tasks:

#### Authorization and Security:
- JWT configuration
- Service to manage JWT
- Handle Authorization

#### User Registration and Authentication:
- Implement user registration with data validation and password encryption (using hashing).
- Implement user login with JWT tokens for authentication.

#### Password Reset and Profile Management:
- Functionality to reset passwords via email.
- Allow users to edit their profile (name, email, password).

---

## Phase 3 - Expense and Income CRUD Operations:

### Objectives:
- **Expense and income tracking**: Enable users to manage their personal finances efficiently.
- **Category customization**: Allow for more flexible and personalized expense tracking through category management.

### Tasks:

#### Expenses and Income Operations:
- Implement CRUD for Expenses and Income:
  - Add, read, update, and delete records.
  - Read operation with filters

#### Expense Categories:
- Implement the use of default categories and the ability for users to create custom categories.

---

## Phase 4 - Budgeting and Goals:

### Objectives:
- **Budgeting management**: Empower users to set and monitor budgets to improve their financial discipline.
- **Savings tracking**: Help users create and track financial goals with clear milestones.

### Tasks:

#### Budgeting and Alerts:
- Implement logic to allow users to set a monthly budget.
- Implement alerts when the user is close to exceeding the budget (e.g., at 80% of the budget).

#### Savings Goals:
- Allow users to create savings goals with a monetary target and a deadline.
- Implement progress tracking towards savings goals with automatic notifications upon reaching milestones.

#### Summaries:
- Generate monthly summaries showing total income, total expenses, and remaining budget.

---

## Phase 5 - Final Enhancements and Insights:

### Objectives:
- **Advanced notifications and automation**: Enhance the user experience with automated recurring transactions and goal reminders.
- **Data insights**: Provide deep insights into spending patterns and trends to help users make informed financial decisions.

### Tasks:

#### User Notifications:
- Implement automatic notifications via email or in-app messages for goal milestones and budget alerts.

#### Recurring Expenses:
- Add support for recurring expenses that are automatically added each month (e.g., rent, subscriptions).

#### Expense Insights and Reports:
- Provide advanced reports that show spending patterns, such as highest spending category and most expensive month.

#### Currency Conversion (Optional):
- Implement logic to convert expenses in different currencies to the user's preferred currency using currency conversion services.

#### Dockerization:
- API dockerization
- Add image to Docker compose
