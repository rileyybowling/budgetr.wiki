# Details
This class will contain the data needed for the expense object. 

***

# Necessary Elements

`import SwiftData`  
> This simply imports the SwiftData framework that makes persistence easier to manage.

`@Model`
> This macro allows persistence through the app.

`var category: String`
> creating the category variable.

`var amount: Double`
> creating the amount variable.

`var date: Date`
> creating the date variable.

`init(category: String, amount: Double, date: Date) {}`
> Expense object initializer.
