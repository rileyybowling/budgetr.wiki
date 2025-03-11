# Details
This class allows the user to add an expense. The value of this expense will be taken out of the budget that has been specified by the user. 

***

# Necessary Elements
`import SwiftUI`  
> This simply imports the SwiftUI framework that makes UI work easier to do and manage.

`struct AddExpenseView : View`
> struct of the class.

`@Environment(\.modelContext) private var modelContext`  
> Creates the `modelContext` that will hold our persisting `@Model` data.  

`@Environment(\.dismiss) private var dismiss`  
> Will allow us to dismiss the screen when done. 

`@State private var category: String = ""`
> creating the category variable that will later be linked to an i/o source.

`@State private var amount: Double = 0.0`
> creating the amount variable that will later be linked to an i/o source.

`@State private var date: Date = Date()`
> creating the date variable that will later be linked to an i/o source.

`var body : some View`
> the block that will hold the UIView code

