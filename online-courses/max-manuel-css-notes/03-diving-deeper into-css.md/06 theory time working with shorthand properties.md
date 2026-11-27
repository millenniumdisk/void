shorthand properties combine values of multiple properties in a single property (shorthand property)

omit one from the three properties

if only two properties are set and one property isn't set in width, style and color of border, the default will be used so no border might be displayed or the border will become solid even if you want it to be dashed

if you don't specify, the default will be used

```css
border-wdith: 2px;
border-color: orange;
border-style: dashed;
```

instead of dashed, style can be solid
```css
border-style: solid;
```
or dotted

order of values doesn't matter as long as values don't use the same type of value
```css
border: 2px dashed orange;
```

margin also got a shorthand

```css
margin-top: 5px;
margin-right: 10px;
margin-bottom: 5px;
margin-left: 10px;
```

set margin values in an order of top, right, bottom and left margin
```css
margin: 5px 10px 5px 10px;
```

when top and bottom are of the same values and when the same applies to the left and right margin, first value is for top and bottom while second value is for left and right margin
```css
margin: 5px 10px;
```

applies value to all margins
```css
margin: 10px;
```

use shorthand if you can because it is shorter and cleaner code

you can use shorthand and then in another class with higher specificity, you can overwrite one part of that shorthand

like in border, width can only be changed but color and style will be unchanged