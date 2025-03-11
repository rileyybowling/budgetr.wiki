# Details

This class will provide the view that will allow the user to edit or create their budget.

***

# Necessary Elements
`import SwiftUI`  
> This simply imports the SwiftUI framework that makes UI work easier to do and manage.

`struct BudgetEditView : View`
> struct of the class.

`@Environment(\.modelContext) private var modelContext`  
> Creates the `modelContext` that will hold our persisting `@Model` data.  

`@Bindable var budget: Budget`  
> fetch or create the budget. 

`var body : some View`
> the block that will hold the UIView code

