> Warning: This guide assumes that you know the basics of handling JSON files

A Menu is a list of food or meals that the player can purchase and eat in a shop. They are stored in the **scripts\FoodShops\Menus** directory.

## The Menu Itself

The Menu files consist of a JSON Object with a unique GUID/UUID (**id**) and a list of meals that the user can purchase (**meals**).

A simple Menu with no items will look something like this:

```js
{
    "id": "afae87a4-c82c-4e1b-a0bc-ba730be60bf4",
    "meals": [
    ]
}
```

You can get a GUID/UUID by using 3rd Party sites like [uuidgenerator.net](https://www.uuidgenerator.net) or Editor Extensions like [UUID Generator for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=netcorext.uuid-generator).

## The Meals

The Meals on the list are JSON objects with the following information:

* **name**: The name of the meal (string)
* **price**: The monetary price of the meal (int)
* **health**: The health bonus that the item gives (int)
* **description**: A short description of the meal (string)
  * The description is optional

A Meal with a description would look something like this:

```js
{
    "name": "The Chilean",
    "price": 4,
    "health": 20,
    "description": "Avocado, Tomato and Aji Pebre."
}
```