# Recipe Calculator
Recipe Calculator is an app where users can calculate exactly how much their recipe costs
​
## Audience
This app is for users who enjoy cooking and would like to know how much each recipe costs.
​
## Experience
A user opens the app, stores information about their ingredient prices from their grocery stores, and create a recipe listing all ingredients and amounts. Once that's done, they can hit the calculate button and users will know how much the recipe costs
​
# Technical
## Models

- Produce:
<br>name: String</br>
<br>amount: Double</br>
<br>units: Unit(Enum)</br>

- enum Unit:
<br>case imperial</br>
<br>case metric</br>

- Recipe:
<br>name: String</br>
<br>ingredients: [produce]</br>
<br>price: Double</br>

page one:
- image logo: UIImage
- UITextView: with the button inside 
- button to next page: UIButton

page two: main pages you can scroll between ("produce" page and "recipes" page)
- navigation bar: 'Recipes'
- table view cell: for all the recipes
- one table view cell expanded once clicked on

- navigation bar: 'produce'
- table view cell for your produce/ ingredients from the grocery store

page three: after tapping on a table view cell

<br>   -    navigation bar (recipe name)</br>
<br>   -    UITextField (recipe name)</br>
<br>   -    label above table view cell('ingredients')</br>
<br>   -    table view cell</br>
<br>   -       drop down bar</br>
<br>   -       UITextfield(for amount in Doubles)</br>
<br>   -       UITextview(amount of ingredients in units)</br>
<br>   -    UIButton: calculate button</br>
<br>   -    UITextView(for the calculated recipe price)</br>


## Views
![](https://user-images.githubusercontent.com/41022840/43167453-8908e548-8f4e-11e8-8c6e-7027351e722f.jpg)
![](https://user-images.githubusercontent.com/41022840/43167765-b1cab83e-8f4f-11e8-9f43-3469852c2714.jpg)
​
## Controllers
- Produce controller
- Recipe's controller
- specific recipe's controller
​
## Other
--
​
# Weekly Milestone
## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]
- create scrollable pages [main page which scrolls through two pages] maybe also include the small circles indication which page you are currently on.

- work on the 'produce' page. have a navigation bar, have a drop down TextView which explains what the page does,
make sure the drop down text can be "x'd" out and never show again, create table view cells. with plus signs for users to be able to add more ingredient information they want to store
- work on when the user taps on a table view cell, the table view cell expands and the rest of the page fades.
- the highlighted table view cell will let you include your ingredient name, amount, and price you bought your ingredient for.
- work on the 'recipes' page. have a navigation bar, have a drop down textView which can be deleted by users, have table view cells with + signs for users to add recipes.
- create a new page on top of the 'recipes' page where there will be a navigation bar with a back button and the title of the navigation bar will be addressed by the user inside the page which will have a textField.(the text in the text field will be the title on the navigation bar which will also be the title in the table view cell on the previous page)
​
## Week 5 - Finish Features
[List of tasks to complete the implementation of features]
- create 'ingredients' label under the UITextField
- create a drop down bar where users choose ingredients they stored in the 'produce' page.
- create a UILabel which will change automatically when chosen the ingredient from the 'produce' page because the amount in units is already stored in produce page.
- create 1 UITextFields in line with the drop down bar where users input the amount they used for that ingredient.
- create a button saying 'calculate price' and near that button, the price of the recipe will show up

​
## Week 6 - Polish
[List of tasks needed to polish and ship to the app store]
- create a logo (cooking pots and pans)
- create the first page which will transition into the next two main pages from tapping a button
- make sure that once the main page(s) opens, the first page no longer appears after you have refreshed the app
- add the page description for the produce page and recipe page.
- color balance used within the app
- rounded buttons
- strong colors and faded colors for importancy

