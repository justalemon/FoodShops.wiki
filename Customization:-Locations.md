> Warning: This guide assumes that you know the basics of handling JSON files

Adding a new location is easy! You just need to create a new JSON File with the information of the Food Shop and that's it.

A Location consists of a base JSON Object and various properties.

# Step by Step

## Name

The name can be specified in the **name** property of the JSON Object. This can be any text as long as is supported by the game (otherwise you get squares instead of the correct characters).

```js
    "name": "Bean Machine",
```

## Banner

You can set a custom Banner on the purchase menu via the **banner_txd** and **banner_texture** properties. The texture needs to have the same aspect ratio as a standard banner.

```js
    "banner_txd": "foodshops",
    "banner_texture": "bean_machine",
```

## Trigger

This is the location of the red marker used to open the menu on interaction. This is a JSON Object with **x**, **y** and **z** properties, like this:

```js
    "trigger": {
        "x": 280.65,
        "y": -971.93,
        "z": 28.5
    },
```

## Interior

If your new shop is located on an interior, we recommend that you set this property as part to detect the prescience of an interior in a specific location. This will check if the interior is present during startup and refuse to load the location if is missing.

You can either set the **x**, **y** and **z** properties for marking the location where the interior is:

```js
    "interior": {
        "x": 281.19,
        "y": -970.12,
        "z": 29.42
    },
```

Or set it to `null` if your location is not inside of an interior or you want this check disabled (not recommended):

```js
    "interior": null,
```

## Ped Information

FoodShops creates a Ped that will be the person on the counter selling you the food that you requested.

This information is stored as a JSON Object called **ped**.

### Position

This is the **pos**ition where the Ped will be spawned. It takes a JSON Object with **x**, **y** and **z** properties.

```js
        "pos": {
            "x": 280.53,
            "y": -973.19,
            "z": 28.42
        },
```

### Heading

The **heading** or rotation of the ped. This is a floating point number.

```js
        "heading": 350.84,
```

### Model

The **model** name or hash of the ped.

This can be either a string with the model name:

```js
        "model": "s_f_m_sweatshop_01"
```

Or a model hash as a signed integer:

```js
        "model": 824925120
```

## Camera

FoodShops creates a camera pointing to the Ped's head. This is used to bring a bit more immersion like GTA San Andreas.

This information is stored as a JSON Object called **cam**.

### Position

The **pos**ition of the camera as a JSON Object with **x**, **y** and **z** properties.

```js
        "pos": {
            "x": 280.61,
            "y": -971.99,
            "z": 30.07
        },
```

### FOV

The **fov** or Field of View of the camera as a floating point number.

```
        "fov": 40
```

## Menus

This one is a little bit special. The **menus** property contains a list of UUID/GUID Identifiers used to link Menus with the Locations.

The UUID/GUIDs can be seen in the **id** property of the JSON Files in the Menus directory. For example, if your menu looks like this:

```js
{
    "id": "49ca6e7a-38b6-4704-a0e3-58bd2a54f3fe",
    "meals": [
        {
            "name": "Coffee",
            "price": 2,
            "health": 10
        },
        ...
```

Then your UUID/GUID is "49ca6e7a-38b6-4704-a0e3-58bd2a54f3fe". This UUID/GUID can be specified like this in your location file:

```js
    "menus": [
        "49ca6e7a-38b6-4704-a0e3-58bd2a54f3fe"
    ]
```

Because this is a list, you can specify more than one menu. For example:

```js
    "menus": [
        "49ca6e7a-38b6-4704-a0e3-58bd2a54f3fe",
        "774c71be-3333-4812-aa11-a6384312d285"
    ]
```

# From an Example

You can learn how to add new Locations by checking the JSON Files in the [Menus directory](https://github.com/justalemon/FoodShops/tree/master/FoodShops/FoodShops/Locations).