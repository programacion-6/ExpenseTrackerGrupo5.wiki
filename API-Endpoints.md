## User Endpoints

1. **POST /api/auth/register**
   Registers a new user.

    - **Request body:**
        ```json
        {
            "name": "string",
            "email": "string",
            "password": "string"
        }
        ```

2. **POST /api/auth/login**
   Authenticates a user and returns a JWT token.

    - **Request body:**
        ```json
        {
            "email": "string",
            "password": "string"
        }
        ```

3. **PUT /api/user/profile**
   Updates user profile details.

    - **Request body:**
        ```json
        {
            "name": "string",
            "email": "string",
            "password": "string"
        }
        ```

4. **POST /api/auth/password-reset**
   Sends an email to reset the user's password.

    - **Request body:**
        ```json
        {
            "email": "string"
        }
        ```

5. **POST /api/auth/password-reset/verification**
   Verify the code sent and try to reset the password
    - **Request body:**
        ```json
        {
            "code": "string",
            "email": "string",
            "newPassword": "string"
        }
        ```

## Expense Endpoints

1. **POST /api/expenses**
   Creates a new expense.

    - **Request body:**
        ```json
        {
            "currency": "BS",
            "amount": 100.0,
            "description": "some description",
            "category": "food",
            "date": "yyyy-mm-dd"
        }
        ```

2. **GET /api/expenses**
   Retrieves all expenses for the user.
   **Response:**

    ```json
    [
        {
            "id": "some-id",
            "currency": "BS",
            "amount": 100.0,
            "description": "some description",
            "category": "food",
            "date": "yyyy-mm-dd",
            "createdAt": "yyyy-mm-dd"
        }
    ]
    ```

3. **GET /api/expenses/filter/date**
   Retrieves all expenses for the user with optional filtering (by date, category).

    - **Request body**
        ```json
        {
            "startDate": "yyyy-mm-dd",
            "endDate": "yyyy-mm-dd"
        }
        ```

4. **GET /api/expenses/filter/category**
   Retrieves all expenses for the user with optional filtering (by date, category).

    - **Request body**
        ```json
        {
            "category": "food"
        }
        ```

5. **GET /api/expenses/{id}**
   Retrieves a single expense by its ID.
   **Response:**

    ```json
    {
        "id": "some-id",
        "currency": "BS",
        "amount": 100.0,
        "description": "some description",
        "category": "food",
        "date": "yyyy-mm-dd",
        "createdAt": "yyyy-mm-dd"
    }
    ```

6. **PUT /api/expenses/{id}**
   Updates a specific expense, make or remove recurrence.

    - **Request body:**
        ```json
        {
            "currency": "BS",
            "amount": 100.0,
            "description": "some description",
            "category": "food",
            "date": "yyyy-mm-dd",
        }
        ```

7. **DELETE /api/expenses/{id}**
   Deletes an expense.

## Recurrent Expense Endpoints

1. **POST /api/recurrentexpenses**
   Creates a new recurrent expense.

    - **Request body:**
        ```json
        {
            "currency": "BS",
            "amount": 100.0,
            "description": "some description",
            "category": "food",
            "date": "yyyy-mm-dd"
        }
        ```

2. **GET /api/recurrentexpenses**
   Retrieves all recurrent expenses for the user.
   **Response:**

    ```json
    [
        {
            "id": "some-id",
            "currency": "BS",
            "amount": 100.0,
            "description": "some description",
            "category": "food",
            "date": "yyyy-mm-dd",
            "createdAt": "yyyy-mm-dd"
        }
    ]
    ```

3. **GET /api/recurrentexpenses/{id}**
   Retrieves a single expense by its ID.
   **Response:**

    ```json
    {
        "id": "some-id",
        "currency": "BS",
        "amount": 100.0,
        "description": "some description",
        "category": "food",
        "date": "yyyy-mm-dd",
        "createdAt": "yyyy-mm-dd"
    }
    ```

4. **PUT /api/recurrentexpenses/{id}**
   Updates a specific expense, make or remove recurrence.

    - **Request body:**
        ```json
        {
            "currency": "BS",
            "amount": 100.0,
            "description": "some description",
            "category": "food",
            "date": "yyyy-mm-dd"
        }
        ```

5. **DELETE /api/recurrentexpenses/{id}**
   Deletes a recurrent expense.

6. **POST /api/recurrentexpenses/monthlycalculation**
   Automatically log on a monthly basis.

## Income Endpoints

1. **POST /api/income**
   Logs new income.

    - **Request body:**
        ```json
        {
            "currency": "BS",
            "amount": 1000.0,
            "source": "string",
            "date": "yyyy-mm-dd"
        }
        ```

2. **GET /api/income**
   Retrieves all incomes for the user.
   **Response:**

    ```json
    [
        {
            "id": "some-id",
            "amount": 2000,
            "source": "job",
            "date": "yyyy-mm-dd",
            "createdAt": "yyyy-mm-dd",
            "currency": "BS"
        }
    ]
    ```

3. **GET /api/income/{id}**
   Retrieves a single income record by ID.
   **Response:**

    ```json
    {
        "id": "some-id",
        "amount": 2000,
        "source": "job",
        "date": "yyyy-mm-dd",
        "createdAt": "yyyy-mm-dd",
        "currency": "BS"
    }
    ```

4. **PUT /api/income/{id}**
   Updates an income record.

    - **Request body:**
        ```json
        {
            "currency": "BS",
            "amount": 1000.0,
            "source": "string",
            "date": "yyyy-mm-dd"
        }
        ```

5. **DELETE /api/income/{id}**
   Deletes an income record.

## Budget Endpoints

1. **POST /api/budget**
   Sets a monthly budget.

    - **Request body:**
        ```json
        {
            "currency": "BS",
            "budgetAmount": 1000.0
        }
        ```

2. **GET /api/budget**
   Gets the current month's budget and tracks expenses against it.
   **Response:**
    ````json
         {
            "id": "some-id",
            "month": "yyyy-mm-dd",
            "currency": "BS",
            "amount": 1000.0,
            "currentAmount": 500
         }
         ```
    ````

## Goals Endpoints

1. **POST /api/goals**
   Create a new goal.

    - **Request body:**
        ```json
        {
            "currency": "BS",
            "goalAmount": 500,
            "deadline": "yyyy-mm-dd"
        }
        ```

2. **GET /api/goals**
   Get all goals.

    - **Response**

    ```json
    [
        {
            "id": "some-id",
            "goalAmount": 500,
            "currentAmount": 210,
            "deadline": "yyyy-mm-dd",
            "createdAt": "yyyy-mm-dd",
            "currency": "BS"
        },
        {
            "id": "some-id-2",
            "goalAmount": 600,
            "currentAmount": 210,
            "deadline": "yyyy-mm-dd",
            "createdAt": "yyyy-mm-dd",
            "currency": "BS"
        }
    ]
    ```

3. **GET /api/goals/actives**
   Get all active goals.

    - **Response**
        ```json
        [
            {
                "id": "some-id",
                "goalAmount": 500,
                "currentAmount": 210,
                "deadline": "yyyy-mm-dd",
                "createdAt": "yyyy-mm-dd",
                "currency": "BS"
            },
            {
                "id": "some-id-2",
                "goalAmount": 600,
                "currentAmount": 210,
                "deadline": "yyyy-mm-dd",
                "createdAt": "yyyy-mm-dd",
                "currency": "BS"
            }
        ]
        ```

4. **DELETE /api/goals/{id}**
   Delete a goal.

5. **GET /api/goals/{id}**
   Get a goal by ID.

## Insights Endpoints

1.  **GET /api/summary/monthlyexpenses**
    Gets a monthly summary of income and expenses.
    -   **Response:**
        ```json
        {
            "totalIncome": 2300,
            "totalExpenses": 1200,
            "remainingBudget": 300,
            "highestSpendingCategory": "food",
            "currency": "BS"
        }
        ```
2.  **GET /api/summary/expenseinsights**
    Provide insights into spending patterns, e.g., highest spending category, or most expensive month.

    -   **Response:**

        ```json
        {
            "totalExpenses": 1200,
            "HighestSpendingCategory": "food",
            "MostExpensiveMonth": "yyyy-mm-dd",
            "Currency": "BS"
        }
        ```