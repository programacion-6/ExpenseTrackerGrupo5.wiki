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

4. **POST /api/auth/password-reset/verification**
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
       "amount": 100.0,
       "description": "some description",
       "category": "food",
       "date": "yyyy-mm-dd"
     }
     ```

2. **GET /api/expenses**
   Retrieves all expenses for the user with optional filtering (by date, category).
   - **Query params:**
     ```
     ?startDate=yyyy-mm-dd&endDate=yyyy-mm-dd&category=string
     ```

3. **GET /api/expenses/{id}**
   Retrieves a single expense by its ID.

4. **PUT /api/expenses/{id}**
   Updates a specific expense.
   - **Request body:**
     ```json
     {
       "amount": 100.0,
       "description": "string",
       "category": "string",
       "date": "yyyy-mm-dd"
     }
     ```

5. **DELETE /api/expenses/{id}**
   Deletes an expense.

## Income Endpoints

1. **POST /api/income**
   Logs new income.
   - **Request body:**
     ```json
     {
       "amount": 1000.0,
       "source": "string",
       "date": "yyyy-mm-dd"
     }
     ```

2. **GET /api/income**
   Retrieves all incomes for the user.

3. **GET /api/income/{id}**
   Retrieves a single income record by ID.

4. **PUT /api/income/{id}**
   Updates an income record.
   - **Request body:**
     ```json
     {
       "amount": 1000.0,
       "source": "string",
       "date": "yyyy-mm-dd"
     }
     ```

5. **DELETE /api/income/{id}**
   Deletes an income record.

## Budget & Insights Endpoints

1. **POST /api/budget**
   Sets a monthly budget.
   - **Request body:**
     ```json
     {
       "budgetAmount": 1000.0,
       "month": "yyyy-mm"
     }
     ```

2. **GET /api/budget**
   Gets the current month's budget and tracks expenses against it.

3. **GET /api/summary/monthly**
   Gets a monthly summary of income and expenses.

4. **POST /api/goals**
   Creates a savings goal.
   - **Request body:**
     ```json
     {
       "goalAmount": 5000.0,
       "deadline": "yyyy-mm-dd"
     }
     ```

5. **GET /api/goals**
   Retrieves savings goals and tracks progress.
