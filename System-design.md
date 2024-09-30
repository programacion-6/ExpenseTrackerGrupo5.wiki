# High-Level Diagram
![Screenshot from 2024-09-16 07-39-32](https://github.com/user-attachments/assets/b3474bc8-b43b-43d2-b2fe-992475c4d831)
**Go to** [Link](https://drive.google.com/file/d/1-T2PFm3Y85J2vZFViRYweUgMtFT-120Q/view?usp=sharing) **for more details**
# Flow
![Screenshot from 2024-09-30 09-29-13](https://github.com/user-attachments/assets/e4199d68-cf9e-49f5-ab97-d98122c31517)

# Domain

## Entities

### User:
- **Id**: Guid
- **Name**: string
- **Email**: string
- **PasswordHash**: string
- **CreatedAt**: DateTime

### Expense:
- **Id**: Guid
- **UserId**: Guid
- **Currency**: string
- **Amount**: decimal
- **Description**: string
- **Category**: string
- **Date**: DateTime
- **CreatedAt**: DateTime
- **IsRecurrent**: boolean

### Income:
- **Id**: Guid
- **UserId**: Guid
- **Currency**: string
- **Amount**: decimal
- **Source**: string
- **Date**: DateTime
- **CreatedAt**: DateTime

### Budget:
- **Id**: Guid
- **UserId**: Guid
- **Month**: DateTime (solo el mes y el año, pero DateTime es útil para comparaciones)
- **Currency**: string
- **Amount**: decimal
- **CurrentAmount**: decimal

### Goal:
- **Id**: Guid
- **UserId**: Guid
- **Currency**: string
- **GoalAmount**: decimal
- **Deadline**: DateTime
- **CurrentAmount**: decimal
- **CreatedAt**: DateTime

---

# API Responses

## MonthlySummary:
Este modelo proporcionará un resumen mensual de ingresos, gastos y presupuesto.

- **TotalIncome**: decimal
- **TotalExpenses**: decimal
- **RemainingBudget**: decimal (puede ser negativo si se excedió el presupuesto)
- **HighestSpendingCategory**: string
- **Currency**: string

## ExpenseInsightsResponse:
Este modelo proporcionará información sobre los patrones de gasto.

- **TotalExpenses**: decimal
- **HighestSpendingCategory**: string
- **MostExpensiveMonth**: DateTime (mes y año)
- **Currency**: string
