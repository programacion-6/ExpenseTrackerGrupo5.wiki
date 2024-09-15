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
