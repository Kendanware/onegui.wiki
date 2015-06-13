# Stylesheet (.ogs)
One GUI allows a developer to create a stylesheet file using the extension '.ogs'. Using stylesheets makes the separation between styling and component functionality easier to maintain in the long run and gives the opportunity for allowing user interface developers to change styling without touching any Java code.

## Syntax
The stylesheet syntax is heavily influenced by the HTML Cascading StyleSheets (CSS files) allowing for a lower learning curve to get into the styling quickly.

```
stylename {
    backgroundColor: #00ff00ff; // This is the background color for this style
}
```

Above is a simple example of what the syntax looks like, in order to define a style you simply provide a name followed by curly brackets for opening and closing the style block just like in CSS. You can also use comments in the stylesheet using double slashes (//) ending with a new line character like seen above.

It is also possible to provide the same styling properties for several styles as well as later overriding styling properties.

```
first, second {
    backgroundColor: #00ff00ff; // This is the background color for this style
    width: 100px;
}

second {
    width: 250px;
}
```

In this example we create two styles, `first` and `second`, both with the same `backgroundColor` and `width` properties. However we later also define the `second` style again, this time only overriding the `width` property. This is an easy way of providing base properties for something like a `button` and then have a second style for `button-large` which simply overrides the size properties and makes a bigger button.

## Dimensions
Later on when reading about various properties you will notice the type of the property being `Dimension`. This is a slightly special type which means that sizes can be defined in various ways. There are currently four different Dimension Types.

### Pixels (px)
Just as the name implies, values are given in pixels, much like in CSS where the px suffix is used. For instance `width: 55px`.

### Percent (%)
A value can also be specified in percent. This usually means that the size will be a percentage size of it's parent. For instance `height: 50%`.

### Percent of Height (%h)
This allows for defining a `width` in specific which is the percentage of the `height` value in the same style. For instance if `height: 50px` and `width: 50%h`, then the width is actually `25px`. One useful application of this is when you have an item which spans the entire height of a row which is unknown and you then want the width to be the same as the height in order to create a square panel or image. In such a case you would set `height: 100%` and `width: 100%h`.

### Percent of Width (%w)
This is the same as Percentage of Height except it's of width, see above for more detailed explanation of usage.

## Colors
Color is specified using a hex string with an additional two characters at the end for defining the alpha/opacity. For the color white this would be `#ffffffff`, eight characters long with a full alpha/opacity. If we wanted to have a black color with full alpha/opacity we would write `#000000ff`.

