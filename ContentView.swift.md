# Details
This file is used as the main page for the app. Here, the user will be able to see a chart of how much progress they have made on their budget and in what categories that money was spent. 

The code of this class is very simple, as it mainly just presents other classes in a body.

***

# Necessary Elements
`import SwiftUI`  
> This simply imports the SwiftUI framework that makes UI work easier to do and manage.

`@Environment private var modelContext`  
> Creates the `modelContext` that will hold our persisting `@Model` data.  

`@Query private var budgetEntries`  
> Lets us fetch the `modelContext` data.

`var body : some View`
> the block that will hold the UIView code

