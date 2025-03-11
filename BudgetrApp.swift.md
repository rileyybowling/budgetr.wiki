# Details
This class acts as the delegate for our app, hence why it needs the @main macro. This is a simple class that will simply launch ContentView.swift

***

# Necessary Elements
`@main`  
> This simply tells the compiler that this is our main class since we do not have an AppDelegate.swift class (because we are using SwiftUI, not UIKit)

`struct BudgetrApp : App`  
> Also asserts that this is the main class and the app's launching point

`var body : some View`
> the block that will hold the UIView code

