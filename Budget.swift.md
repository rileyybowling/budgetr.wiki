# Details
This is the file that will hold the budget object, of which a new instantiation will be created when the user creates a new budget. This object hold the name of the budget as a `String`, the limit of the budget as a `Double`, and an initializer. This class also contains the `@Model` macro, allowing Swifts automatic persistence to do its job and keep track of the budget even after the user closes the app. 

***

# Necessary Elements

`import SwiftData`
> This simply imports the SwiftData framework that makes managing persistence easier. 

`@Model`  
> This macro allows persistence through the app.

`var name: String`  
> name variable.  

`var limit: Double`  
> limit variable.

`init(name: String, limit: Double) {} `
> initializer to create a budget object

