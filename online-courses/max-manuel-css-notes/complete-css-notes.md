---
layout: post
title: CSS Properties
---

# CSS Properties

## Shorthand
When using shorthand, other properties are also overwrites other properties because it will initialize other properties as default even if only one value is added.
Short way of writing CSS code. If a value is omitted, the default value will be used so the style might not apply like in `border: 3px black;`. Order of values doesn't matter as long as values aren't the same.

Use shorthand and then use specific subproperty to override a part of the shorthand.

Add a border but left border is removed.
```css
border: 4px solid black;
border-left: none;
```

## Background Property (Shorthand)
Change the background color of the element. Using `url("")` and adding an image path will need width and height with px values and not percent values when `position: fixed` is not placed. Use `position: fixed` to make the image be out of the document flow and be able to use percent values in height and width.
```css
h1 {
	background: violet;
}
```

Image value comes first then position values and then size values. 

Setting only one `border-box` will put it as value for both origin and clip.
`background: url("freedom.jpg") left 10% bottom 20%/cover no-repeat border-box`

Order matters so `border-box` is set for origin and `padding-box` is set for clip.
`background: url("freedom.jpg") left 10% bottom 20%/cover no-repeat border-box padding-box;`

Local can be placed as last value.

### Background Image Property
Multiple background images can be defined.
`background-image: url("freedom.jpg");`

### Linear Gradient
Linear and radial gradients are treated as images.

First argument is the direction which can be ommitted which will make first argument to be color. Default direction is vertically. It is from top to bottom.
`background-image: linear-gradient(red, blue);`

From top to bottom.
`background-image: linear-gradient(to bottom, red, blue);`

From top right to bottom left.
`background-image: linear-gradient(to left bottom, red, blue);`

`background-image: linear-gradient(to left top, red, blue);`

`background-image: linear-gradient(to right top, red, blue);`

Start from bottom left to top right.
`background-image: linear-gradient(30deg, red, blue);`

Start from bottom to top.
`background-image: linear-gradient(0deg, red, blue);`

From top to bottom.
`background-image: linear-gradient(180deg, red, blue);`

We can add as many colors and even hex.
`background-image: linear-gradient(180deg, red, blue, green, yellow, #fa923f);`

We can transition to transparent.
`background-image: linear-gradient(180deg, red, transparent);`

We can use RGBA.
`background-image: linear-gradient(180deg, red, rgba(0, 0, 0, 0.5));`

30% is red. Blue also takes the same space. RGBA also follows the same space taken.
`background-image: linear-gradient(180deg, red, blue, rgba(0, 0, 0, 0.5));`

Red will take 70% of the space.
`background-image: linear-gradient(180deg, red 70%, blue, rgba(0, 0, 0, 0.5));`

At 80%, blue will be finished in occupying space.
`background-image: linear-gradient(180deg, red 70%, blue 80%, rgba(0, 0, 0, 0.5));`

When blue got a lower percent value than red, it will make a hard edge because there is no space for blue to transition. So when blue enters, it is already to late.
`background-image: linear-gradient(180deg, red 70%, blue 60%, rgba(0, 0, 0, 0.5));`

### Radial Gradient
Create a radial gradient.

Default position is in the middle and default shape is ellipse. Start with red color and then use blue.
`background-image: radial-gradient(red, blue);`

Multiple colors can be used.
`background-image: radial-gradient(red, blue, green);`

The only alternative is circle.
`background-image: radial-gradient(circle, red, blue, green);`

Circle will start at the top with at attribute.
`background-image: radial-gradient(circle at top, red, blue, green);`

Start at top left.
`background-image: radial-gradient(circle at top left, red, blue, green);`

Custom values can be used. Move 20% from the left and 50% from top. First is x axis, second is y axis. px values can be used instead of percent values.
`background-image: radial-gradient(circle at 20% 50%, red, blue, green);`

We can add the size after circle. 20px is diameter of the shape except the other part. Size won't have an effect on ellipse because we need to values for size.
`background-image: radial-gradient(circle 20px at 20% 50%, red, blue, green);`

Ellipse with size. First is width and next is height.
`background-image: radial-gradient(ellipse 20px 20px at 20% 50%, red, blue, green);`

`background-image: radial-gradient(ellipse 20px 30px at 20% 50%, red, blue, green);`

`background-image: radial-gradient(ellipse 80px 30px at 20% 50%, red, blue, green);`

The point where blue and green changes is barely touching the edge horizontally.
`background-image: radial-gradient(ellipse farthest-side at 20% 50%, red, blue, green);`

The point where blue and green changes is barely touching the edge vertically so it is top and bottom.
`background-image: radial-gradient(ellipse closest-side at 20% 50%, red, blue, green);`

Closest corner ensures the outermost ring touches the closest corner.
`background-image: radial-gradient(ellipse closest-corner at 20% 50%, red, blue, green);`

Touch the farthest corner.
`background-image: radial-gradient(ellipse farthest-corner at 20% 50%, red, blue, green);`

Color stops can be defined also.
`background-image: radial-gradient(ellipse farthest-corner at 20% 50%, red, blue 70%, green);`

### Background Color Property
`background-color: red;`
Only one background color can be defined. If defined with background image, the color won't show because the image is in front.

### Background Size Property
Change size of background image.

Set width of image to 100 pixels. Height adjusts to keep the aspect ratio when not specified.
`background-size: 100px;`

Image can be distorted when height is also specified.
`background-size: 300px 100px;`

Percent value can be used.

Take 50% of available space.
`background-size: 50%;`

50% width and 100% height.
`background-size: 50% 100%;`

If you don't want to distort it (keep aspect ratio), auto can be used for width.
`background-size: auto 100%;`

When height is undefined like in `background-size: 100%;`, it is the same as `background: 100% auto;`. Image will take full width of container and will not overlap in all sides even if if image height doesn't match container height. The image is automatically cropped. We can control how the image is cropped.

Predefined value is cover. Cover is the same as `background-size: 100%;`. It may look like cover is making the image be 100% in width but it is not. Cover finds what is the important value to be aligned to background image. Image is landscape so cover will set width to 100% because height is lesser than width. Portrait mode container is opposite. Cover always set image to fill the entire container.
`background-size: cover;`

Makes sure the whole image is seen in the container but will make whitespace appear on the container. Might not fill the entire container.
`background-size: contain;`

Using a small px value will make multiple small images be the background.

### Background Repeat
Image is set to repeat as default value.

`background-repeat: no-repeat;`

Repeat in x axis.
`background-repeat: repeat-x;`

Repeat in y axis.
`background-repeat: repeat-y;`

### Background Position Property
First value defines x axis which is for how the left edge of the image should be positioned relative to left edge of the container. 

Move the background image to the right by 20 pixels.
`background-position: 20px;`

Second value is for y axis which is top.
`background-position: 20px 50px;`

Percent can be used but to define how much can be excess. Width is not affected since it is all being displayed.
Only 10% will be cropped at the top.
`background-position: 10%;`

Left part of excess space which we have none is at the edge.
`background-position: 0%;`

Excess space should go to top when there is second value.
`background-position: 0% 10%;`

50% means excess that don't fit in the container, 50% at the top will be cropped and 50% at the bottom will be cropped.
`background-position: 0% 50%;`

100% means excess that should be cropped will be cropped at the top 100% and nothing will be cropped at the bottom.
`background-position: 0% 100%;`

Center is a predefined value. It is the same as setting `background-position: 50% 50%;`
`background-position: center;`

left and top are predefined values. It is the same as setting `background-position: 0% 0%;`. It means left side and top side will both be not cropped.
`background-position: left top;`

Bottom will not be cropped.
`background-position: left bottom;`

Percent can be combined with predefined values.

Crop left side by 10% and crop bottom side by 20%.
`background-position: left 10% bottom 20%;`

### Background Origin Property
Background origin is like box sizing. Default got space in left and right border but not in top and bottom if image is cropped.
`background-origin: border-box;`

Content box is not the default.

There will be padding that will appear because we are setting height and width of image but only content and not including padding and border.
`background-origin: content-box;`

Default value. Content and padding will be included but not border.
`background-origin: padding-box;`

### Background Clip Property
It is where we want to clip or crop the image. Affects the width.

We can use border box value.
`background-clip: border-box;`

Padding box value will mean we are cropping the image after the padding.
`background-clip: padding-box;`

Clip or crop the image before the padding.
`background-clip: content-box;`

### Background Attachment Property
Defines scrolling behavior on image that is not fixed. Rarely used.

`fixed` - Image would not be fixed to the container but the viewport.
`inherit`
`initial`
`local` - Image scrolls with the other content of the container.
`scroll` - Image would stay in place and content would scroll over it above it.
`unset`

### Multiple Backgrounds
It is ok to have multiple backgrounds (image / gradient) and some can be transparent. Only one solid color can be used and it should be at the most bottom layer.

#ff1b68 is used as a fallback background when the image won't load.

The image that will only be modified is #ff1b68 because it is followed by the background properties.
`background: url("images/freedom.jpg") #ff1b68 left 10% bottom 20%/cover no-repeat border-box;`

Use , to add multiple image / gradient. Linear gradient will be on top of image because it comes first.
`background: linear-gradient(), url("images/freedom.jpg") left 10% bottom 20%/cover no-repeat border-box, #ff1b68;`

Add a light brown linear gradient that will go transparent and it starts from bottom to top with 0.6 transparency and 10% color stop.
`background: linear-gradient(to top, rgba(80, 68, 18, 0.6) 10%, transparent), url("images/freedom.jpg") left 10% bottom 20%/cover no-repeat border-box, #ff1b68;`

Each background image can have their own background properties and they are separated by commas.
`background: <image> <properties>, <image> <properties>;`

## Color Property
Change the text color of the element.
`color: green;`

## Font Family Propery
Change the font family of the element. Browser defaults font family can be used like `sans-serif`, `serif`, `monospace`. When a font is imported like in Google Fonts, CSS code can look like `font-family: "Anton", sans-serif;`.
`font-family: sans-serif;`

## Inline CSS
Placed inside the html element that is inside the html file.
```html
<!DOCTYPE html>
<head>
</head>
<body>
	<h1 style="background: #ff1b68;">Learning Tool</h1>
</body>
```

We can use `;`.
```html
<!DOCTYPE html>
<head>
</head>
<body>
	<h1 style="background: red; color: green;">Learning Tool</h1>
</body>
```

## Internal CSS
The css code is still inside the html file.
```html
<!DOCTYPE html>
<head>
	<style>
		h1 {
			background: blue;
		}
	</style>
</head>
<body>
	<h1>Drop Chance calculator</h1>
</body>
```

## External CSS (External Stylesheet)
- The css code is in a different file.
- Create a css file. with a .css file extension like `main.css`
- Add css inside the created file.
- Connect the css file by specifying a stylesheet and `href` or hyper reference attribute will point to the path of the css file inside the html file.

`main.css`
```css
h1 {
	background: red;
}
```

`index.html`
```bash
<!DOCTYPE html>
<head>
	<link rel="stylesheet" href="main.css">
</head>
<body>
	<h1>International News</h1>
</body>
```

If CSS file is inside a `css-files` folder:
```html
<link rel="stylesheet" href="css-files/main.css">
```

## CSS Declaration
A CSS line is a CSS declaration.
```css
<property>: <value>;
```

`background` property and `violet` as value.
```css
background: violet;
```

## CSS Property
A CSS property is what we want to modify.

## CSS Value
A CSS value is the change we want to apply to a property.

## Selector
The name of what we want to select.

## CSS Rule
Needs curly braces. Multiple selectors can be added to multiple elements.
```css
h1 {
	color: green;
}
```

## Color Property
Changes color of text.
```css
h1 {
	color: green;
}
```

## Externally Imported Font
Add our own fonts but might affect performance of the website.
Get fonts in: https://fonts.google.com/
```html
<!DOCTYPE html>
<head>
	<link rel="preconnect" href="https://fonts.googleapis.com">
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
	<link href="https://fonts.googleapis.com/css2?family=Anton&display=swap" rel="stylesheet">
	<link rel="stylesheet" href="main.css">
</head>
<body>
	<h1>International News</h1>
</body>
```

## Font Family Property
Changes how the font looks.

Anton needs to be imported first from Google Fonts.
```css
h1 {
	font-family: "Anton", sans-serif;
}
```

## Selectors

### Element Selector (Tag Selector)
Selects all of the specified element.

Select all `h1` elements.
```css
h1 {
	color: red;
}
```
```html
<!DOCTYPE html>
<html>
	<head>
		<link rel="stylesheet" href="main.css">
	</head>
	<body>
		<h1>This is a heading</h1>
		<p>This is a paragraph</p>
		<div>This is a div</div>
	</body>
</html>
```

### Class Selector
Selects all elements with the specified class.
```css
.blog-post {
	color: red;
}
```
```html
<!DOCTYPE html>
<html>
	<head>
		<link rel="stylesheet" href="main.css">
	</head>
	<body>
		<h1 class="blog-post">This is a heading</h1>
		<p class="blog-post">This is a paragraph</p>
		<div class="blog-post">This is a div</div>
	</body>
</html>
```

### Universal Selector
Selects all elements in the webpage. Universal selector is rarely used.
```css
* {
	color: green;
}
```
```html
<!DOCTYPE html>
<html>
	<head>
		<link rel="stylesheet" href="main.css">
	</head>
	<body>
		<h1>This is a heading</h1>
		<p class="blog-post">This is a paragraph</p>
	</body>
</html>
```

### ID Selectors
Selects only one element with eh specified ID.
```css
#main-title {
	color: blue;
}
```
```html
<!DOCTYPE html>
<html>
	<head>
		<link rel="stylesheet" href="main.css">
	</head>
	<body>
		<h1 id="main-title">This is a heading</h1>
	</body>
</html>
```

### Attribute Selector
Selects all elements with the specified attribute.
```css
[disabled] {
	color: violet;
}
```
```html
<!DOCTYPE html>
<html>
	<head>
		<link rel="stylesheet" href="main.css">
	</head>
	<body>
		<button disabled>This is a button</button>
	</body>
</html>
```

## ID
ID is not only used for styles. It can be used as a bookmark to make the browser jump to the element with the ID when a link is click connected to it. Can only be used once and must be unique.

## Class
Used to specify the group that will be styled. Can be reused.

## Multiple Classes
Multiple classes can be added on an element.
```html
<!DOCTYPE html>
<html>
	<head>
		<link rel="stylesheet" href="main.css">
	</head>
	<body>
		<h1 class="section-title highlighted">Choose Your Plan</h1>
	</body>
</html>
```
```css
.section-title {
	color: pink;
}

.highlighted {
	background: green;
}
```

## Cascading
Cascading means multiple rules can be applied to the same element. When conflicts happens, specificity is used to solve them.

### Specificity
The more specific selector have a higher priority.

Order of Priority:
1. Inline Styles
2. ID Selector
3. Class Selector, Attribute Selector, Pseudo Classes
4. Element Selector (Tag Selector), Attribute Selector

### Order
CSS is parsed from top to bottom so the code that is at the bottom of the file will have a higher priority.

When there are two CSS Rules with the same priority or specificity, the bottom one will be applied.

## Browser Defaults
When using the dev tools in the web browser you can see browser defaults that applies styles to elements. Browser defaults have a very low priority. body and h1 also got default margin. Browser defaults target the element so they override inheritance or property we want to be inherited.

## Inheritance
Inheritance means the element also inherits some styles of the parent element. Inheritance have a very low specificity. It is even below browser defaults.

Instead of using star or universal selector that got a low specificity, we can set a global font by putting it in `body`. 

## Combinator
### Adjacent Sibling Combinator
Select the second element that is immediately after the first element. Both elements should have the same parent.
`div + p`

Multiple chaining:
`div + p + a`

### General Sibling Combinator
Select the second element that is after the first element. Both should have the same parent.
`div ~ p`

### Child Combinator
Select the second element that is a direct child and not a grandchild of first element.
`div > p`

Select the anchor that is inside a paragraphn that is inside a div.
`div > p > a`

### Descendant Combinator
Select the second element that is a descendant of the first element.
`div p`

## Box Model
### Content
The space inside an element.

### Padding
The space surrounding the content of an element.
`padding: 20px;`

### Border
The line surrounding the padding of an element.

Shorthand:
`border: 5px solid black;`

Subproperties:
`border-width: 5px;`
`border-style: solid;`
`border-color: black;`
`border-bottom: 5px solid white;`
`border-left-color: #ff5454;`

### Margin
The space surrounding the border of an element. `auto` as value will make the element fill the left and right space equally which will make it centered but it won't work vertically but `margin: 0 auto;` and `margin: auto;` are both ok to use. `auto` is ok to use even if width is not 100%.
`margin: auto;`

Shorthand:
Set margin to all sides.
`margin: 20px;`

Subproperties:
`margin-top: 5px`
`margin-right: 10px`
`margin-bottom: 5px`
`margin-left: 10px`

Values are placed to set top, bottom, right and left margin.
`margin: 5px 10px 5px 10px;`

Values are placed to set top and bottom then left and right margin.
`margin: 5px 10px;`

## Margin Collapsing
It is when margins of two elements overlap into one combined space. Bigger margin will be applied. Use `margin-top` only or `margin-bottom` most of the time as a good practice.
Margin collapsing will happen in:
- Adjacent siblings where both have margins.
- A parent that got a child or first and or last child have margin (the parent's margin will collapse with the child's margin) [if the parent got a content other than the child, border or padding then this will not occur].
- Element with no content, padding, border or height.

## Width Property
Change the width of the element. Block level elements have width set to 100% by default.

Absolute values can be used:
`width: 300px;`

The element will take 100% width of the page or container.
`width: 100%;`

## Height Property
Change height of the element.

Takes 100% height available from parent container which if it is main then main will be by default only have height to fit only the contents. Set main to an absolute value to make elements inside it be able to use percentage values. If main will have 100% height then body should also have 100% height to be able to pass it down for elements inside main to have 100% height too.
`height: 100%;`

`height: 500px;`

## Box Sizing Property
We can't combine margin even with `border-box`;
`box-sizing: content-box;` - Default value. Height and width applies to the content of the element only.
`box-sizing: border-box;` - Combines content, padding and border in height and width. We can't combine margin even with `border-box;`. `border-box` is usually used for all elements. When placed in body, inheritance won't take effect because the browser sets its own box-sizing for block level element. Use universal selector. Universal selector overrides inheritance and browser defaults.
```css
h1 {
	box-sizing: border-box;
}
```

## Block Element Modified
A way to name elements.

## Inline Level Element
Inline elements don't take the full width. It only takes the needed space for its content so elements can be in one line. Margin top and bottom and padding and width and height (width and height are auto to take space needed by content) can't be set since they won't have an effect. A line break will be placed if the content of the element take a lot of space. Uses box model. Will push elements with border. Width has no effect on inline elements.
- `a`
- `span`
- `img`

## Block Level Element
Takes the full available width minus margin and padding. Takes a new line.
- `div`
- `section`
- `article`
- `nav`
- `h1`
- `p`

## Display Property
Changes the behavior of the element. Values: `inline`, `block`, `inline-block` and `none`. `none` makes the element disappear and its position be taken by other elements (taken out of document flow but still part of DOM). Changing inline to block is not that useful. `inline-block` is a mixed behavior and we can set margin top and bottom and padding but only takes the needed space for content so they can be side by side. Flexbox is another tool to position elements instead of using `ineline-block` and setting padding or margin.

Using inline or block as value is useful if you want the behavior to be specific like it should only take space as its content needs or the element should take the full available width.
```css
h1 {
	display: inline-block;
}
```

## Visibility Property
`visible` - Element can be seen.
`hidden` - Element is hidden but the space it is covering won't be taken by other elements (other elements won't fill the empty spot). It is not removed from the document flow and not removed in DOM.
```css
h1 {
	visibility: hidden;
}
```

## Text Align Property
Move text and inline elements to left, right or center.
`text-align: right;`

## Calc Function
`width: calc(100% - 49px);`

## Text Decoration Property
For anchors, `underline` is default value. Setting `text-decoration: none;` to container with anchors won't remove underline because of browser defaults so `none` can't be inherited. `overline` is another value that puts a line above the letters. `line-through` as value to put a line to the middle of letters.

Remove underline of anchor.
`text-decoration: none;`

Dotted line.
`text-decoration: line-through dotted;`

Colors can be added.
`text-decoration: underline dotted red;`

Wavy can be used.
`text-decoration: underline wavy red;`

`text-decoration: overline wavy red;`

## Font Weight Property

Make the text bold.
`font-weight: bold;`

## Font Size Property
Change size of text.
`font-size: 22px;`

## Vertical Align Property
Moves the position of text to the middle vertically. `top` and `middle` are values.
`vertical-align: middle;`

## Pseudo Classes
Select a state of an element or be be precise on what we want to style.

Add hover effects.

Hover effect.
```css
a:hover {
	color: white;
}
```

Effect on holding mouse button.
```css
a:active {
	color: white;
}
```

`:first-of-type` - Style the first element of sibling elements of the same type.

`:focus` - Style selected input elements.

`:first-child`

`:invalid`

## Pseudo Element
Style a part of an element.

`::first-letter` - Style the first letter of an element like a paragraph.

```css
p::first-letter {
    color: red;
    font-size: 20px;
}
```

`::first-line`

`::after` - Render content through CSS (helpful content that adds to design).
`::before`

## Content Property
Can only be used in `::before` and `::after`. Add content to DOM. We can render icon after a text.
```css
.main-nav__item a::after {
    content: " (Link)";
    color: red;
}
```

## Grouping
Combine selectors with the same declaration set using `,` into one rule.
```css
.main-nav__item a:hover,
.main-nav__item a:active {
    color: white;
}
```

## Border Radius
Round the corners. Setting a value of 50% will make a circle.

`border-radius: <top_left> <top_right> <bottom_right> <bottom_left>;`

`border-radius: 4px 4px 4px 4px;`

`border-radius: 8px;`

## URL Helper Method
Add a background image. URL can be using a link like `http...` or path to file.
`background: url("freedom.jpg");`

## Properties Worth Remembering
`color`
`background-color`
`display`
`padding`
`border`
`margin`
`width`
`height`

## Chained Selector / Combined Selector
Select an anchor with an active class in it. `a .active` is a different selector that selects elements with .active class and got a direct or indirect anchor parent. `a#active` also words as a chain. Not an official selector.
```css
a.active {

}
```

```html
<a href="#" class="active">
```

## Linking / Bookmark
Clicking on anchor makes the browser jump to the element.
```html
<a href="#outro">Outro</a>
```

```html
<section id="outro" class="main-section">
    
</section>
```

## Important Rule
Overwrites specificity and all other selectors.`!important` is almost never used.
```css
div {
	color: red !important;
}
```

## Not Pseudo Class
Reverse certain rules or exclude a certain selector. Applying more than one selector is experimental so use only one selector all the time. Some browsers don't support complex selectors.

Apply blue to elements that is not a paragraph.
```css
:not(p) {
	color: blue;
}
```

Select anchor that is not active.
```css
a:not(active) {
	color: blue;
}
```

We can avoid using :not() by writing in a positive way. We can just use blue as default for all anchors then change color if they have active class. Order need no to be changed since above the tag selector is a more specific selector so it will apply to anchor with active class. Writing positively is better than using :not().
```css
a {
	color: blue;
}
```

## Browser Support
It is important to know if a feature you will be using is working on your target audiences' browsers. `caniuse.com` is useful for checking browser support.

## Box Shadow Property
Blurriness can be ommitted. Spread can also be ommitted. Spread is how big of an area the shadow will cover.
`box-shadow: <x_axis> <y_axis> <blurriness> <spread> <color>;`

`box-shadow: 2px 2px 2px 2px rgba(0, 0 , 0, 0.5);`

Spread is not added.
`box-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);`

## Color Function
`rgb(255, 255, 255)`

Fourth arg is alpha channel (transparency).
1 = not transparent
0.5 = 50% transparent
0 = fully transparent
`rgba(255, 255, 255, 0.5)`

## List Style Property
Can be set to `none` so bullet points won't appear on list items when property is placed in the `ul` or `ol` element.
`list-style: none;`

## Font Shorthand Property
We need two values font size and font family to use the font shorthand property.

`font: inherit;`

Some values are required and some are optional. We can use different values. Order of values is important.

First required value is font size. Second required value is font family. Optional value is font weight. Font weight should be placed first before font size. Another optional value is font variant. Font variant and font weight should be placed first before font size. Font style is an optional value that should be placed first before font size. Font family is last.

`font: italic small-caps 700 1.2rem/2 "AnonymousPro", sans-serif;`

Font style font variant font weight font size/line height, font family

Font shorthand can be used for system font. System font is used in some parts of OS.

We will see font used in menus for the OS.
`font: menu;`

Font used in status bars.
`font: status-bar;`

## Inherit
Applies what would have been inherited and sets those as the style.
`font: inherit;`

## Cursor
Default value is default. Set this in a button to see a pointing hand when on a button.
`cursor: pointer;`

## Outline
It is a browser default that can be seen in dev tools. Go to :hov. It is the focus pseudo selector. Outline is not part of box model.
`outline: none;`

## Float
Not that much used anymore since flex box is better. Floating elements can be useful to position some elements differently in the document flow. Overwrite default positioning and tell the browser to push the element to left or right. Take out element from document flow and elements below the floated element will take its previous place but the elements below the floated element will float around the floated element. Float is great for positioning an image in text and the text will float around the image. Float is not great for positioning block level elements because the text will respond but block elements won't. We need to make its space be reserved and tell other block level elements after it that they shoudn't respect any previous floatings. We can float text too. Don't use float to position elements.
`float: right;`

`clear: both;` is used to clear both left and right floats.
```html
<div class="clearfix"></div>
```

```css
.clearfix {
    clear: both;
}
#highlighted {
    float: right;
}
```

## Position Property
Changes the position of the element. Can be applied to block and inline element. Position changes will only apply if we use a value that is not `static` so `top: 100px` won't do anything.

Values:
- `static` - Default value.
- `fixed`
  - Takes element out of document flow.
  - Will create a stacking context even if no z index is applied manually.
  - Element will be positioned depending on the viewport (viewport is the positioning context).
- `absolute`
  - Takes element out of document flow.
  - Will only create a new stacking context when you apply a z index manually.
  - Positioning context will be html element if no ancestors or parent got a position property applied.
  - When there is an ancestor with the position property applied, the closest ancestor that got the position property applied will be the positioning context for the element (element will be positioned in relation with the ancestor).
- `relative`
  - Doesn't take the element out of document flow.
  - Will only create a new stacking context when you apply a z index manually.
  - The positioning context is the element itself. We can move an element down and to right from its previous or initial position with `top: 50px` and `left: 50px`. We can push the element out of its parent with a higher value like `top: 300px`.
- `sticky`
  - A new value so there are limitations to it.
  - Browser support is not the best.
  - A combination of relative and fixed.
  - Adding `position: sticky` only won't do anything so also add `top: 20px` and when border space is reached, element will become fixed. If `top: 0` is used then the border around the element will be on edge of viewport when it is turned to fixed.
  - The element won't be fixed anymore when it is the end of the parent's content.

Takes the element out of the document flow making the next element take the previous position of the element with `fixed` but even thought it is changed, it is still visible. Other elements will think the element with `fixed` doesn't exist. `fixed` makes the element behave like an inline block element where its width can be changed. `top: 100px` will have an effect moving the element down. `top: 0` and `margin: 0` will make the element stick to the top edge. The element has the viewport as the position in context so it will stick to the top of viewport. Element's position depends on the viewport.
```css
position: fixed;
```

Change position of elements in document flow. Percent and px values can be used.
`top: 100px;`
`bottom`
`left: 0;`
`right`

`top: 20px;` might mean add 20px to top of current element's position and change its position. It could also mean 20px from the top of our viewport or of our HTML element or of body element or other element. These options are positioning context.

If html or body element got a margin and we want the navigation bar to be on the top, we need to add `top: 0` and `left: 0` but if there is no margin, then there is no need to add them.

## Positioning Context
Defines the anchor point when an element's position change.

## Viewport
The visible part of the website.

## Z Index Property
Z index can be applied when display is set to flex as value and even if no position is added.

Default value is `auto`. `auto` is equal to `0` value. Putting an element above an element with a z index of 0, a higher value is needed which can be 1, 10 or 100. Use a lower value like -1, -10 or -100 to put the element below. To make z index have an impact on the element, the position property should have a value that is not `static`. If z index value is both the same or both are 0, then the order of the elements in the HTML file matters. The element on the bottom most part of the HTML file will be on top of other elements that are at the top of the HTML file.

An element with a low z index can't be behind its parent with a high z index.

## BEM Notation
A convention which is good practice to follow when naming HTML element's classes.

## Overflow
By putting `overflow: hidden` in the parent container, an element with `position` disappear when it is outside its parent container.

When `overflow: hidden` is added to body, it will be passed to html. So it means that body won't have `overflow: hidden` and html got it instead. Just add `overflow: hidden` to both body and html. The same thing will happen if `overflow: hidden` is added to body and `overflow: auto` is added to html.

## Stacking Context
Stacking context is the system on how elements are layered on the webpage in the z dimension. Child elements are considered one unit with the parent container so they don't interfere with the z index of other parent containers that are siblings.

## Images
Images will display their original size by default even if the container's height and width are changed. Select the image and change its height but using 100% won't make it be the size of the container because the image will use its original size. It is because the image is inside an anchor which is an inline element. Set anchor to inline-block to use 100%. The problem is that the anchor isn't an inline-block or block element. This is all we can do in normal images. All the other styling we did in background images can't be done to normal images. Hacky solutions like a -5px margin top sometimes work to move the image to the top a little bit. If you want to do complex styling on an image, use background image but it won't be part of the document flow. It doesn't have its own HTML element that signals that it is an image.

Add a `vertical-align: top` or bottom or set image to block with display to an image element that is inside a container when using it because of a bug that makes box shadow get a whitespace at the bottom part. This bug happens because image is an inline element.

## Filter Property
Applies blurring, grayscale or changing the contrast of an element.

Element without any content but got a background of brown and height and width. Applying filter will turn it into a blurry box.
```css
div {
	background: brown;
	filter: blur(10px);
}
```

MDN contains a list of filters.
We can apply more than one filter.

Grayscale accepts a percent value. 100% means black and white image.
`filter: grayscale(100%);`

A little grey added.
`filter: grayscale(40%);`

Basic support for filters may be not present for IE. Polyfill can be used instead or implement some other fallback or just use filter to enhance the look only and not something that is depended on heavily.

Affects all content.

## SVG
Browser support is decent.
Styling the color of the lines in an SVG can be done by overwriting fill color but it is more related to SVG than CSS and is advanced.

Adding a padding to the container of an SVG can make the SVG small. The SVG got inline styles and they can be overwritten with !important.

Fill property is how SVG is filled.

Stroke property can be added.
`stroke: black;`

Thickness of stroke.
`stroke-width: 10px;`

## Units
px - pixels
% = precentages
rem - root em refers to the font size
em - em also refers to the font size
vh - viewport height
vw - viewport width

Properties where applying units makes sense.

font-size
padding
border
margin
width
height
top
bottom
left
right

Absolute Lengths - Mostly ignore user settings (px ignore browser settings).
- px - Used mostly.
- cm - Don't use in web development.
- mm - Don't use in web development.

Viewport Lengths - Adjusts the size of element we apply to according to the viewport. Lengths that allow us to to adjust our size more dynamically to the viewport.
- vh - Apply viewport lengths with vh. Viewport Height.
- vw
- vmin
- vmax

Font-Relative Lengths - Font-relative lengths adjust to the default font size.
- rem - Apply font-relative lengths with rem.
- em - Apply font-relative lengths with em.

Percent Value Lengths - Special case.

Percent Values

Three Rules to Remember

1. If there is an element with percentage value unit applied like 10% width and got position fixed, containing block will refer to viewport so 10% of viewport or container's width will be the width of the element.
2. Element with a percentage value and got position absolute will have a containing block which is the ancestor's content + padding. The ancestor should have a position that is not static (absolute, relative, fixed or sticky).
3. We have an element and we apply a percetage value to it and it got position static or position relative applied. The containing block is the ancestor's content. The closest ancestor that is a block level element is the containing block. An image which can be 50% or 100% inside a div will only have the 50% or 100% width of the content. Not content + padding. If it's closest parent becomes an inline, element will find the next closest parent that is a block level element as containing block.

When position fixed is applied and there is a width property to an element and percent value is used instead of px.

The position fixed changes how the percentage unit behaves.

Containing Block - Reference point for an element with a percentage unit. It can be an element or a parent with a width like 100px.

The child will have 10px if the child got 10% width.

If position is fixed, instead of element, the viewport becomes the containing block.

top: 0% means the element's top margin will be placed on top of its parent's top.

top: 50% means the element's top margin will be placed on the center of the parent.

bottom: 0% means the element's bottom margin will be placed on the parent's bottom.

bottom: 50% means the element's bottom margin will be placed on the center of the parent.

When the element got a position static or relative and height property is set with a percent value, the containing block will be the closest ancestor that is a block level element. The ancestor is also an element with position static or relative. height 100% won't work because height depends on the content but width 100% works because the value can be found in the containing block. To solve this with percent values, add html element selector and add height 100% and add height 100% to body also. Use position absolute to backdrop to make it go out of document flow and be above the webpage but height 100% is not needed for html and body but backdrop won't cover the whole viewport because testimonial got two margins added to it and margin collapsing happens but there is also no ancestor with position that is not static applied so it will act like position fixed and viewport is the containing block since we used percent value. The backdrop doesn't stick to the viewport though. So change position to fixed. Add top 0 and left 0 to fix margin collapsing.

Fonts without specified font size in a css file will change in size when browser settings font size is changed. If you want to change the font size for all elements in the beginning depending on the browser settings by using html tag selector and using font size 100% but it will overtake browser settings which is a behavior we already have. 75% can be used to make the browser settings default smaller.

## Combining Pixels and Percent Values
We can combine pixels and percent values.

Element will take 65% of the containing block but won't be very big and its max width is 580px.
```css
width: 65%;
max-width: 580px;
```

## Max Width Property
Element won't become more bigger than the limit specified.

Limit is 580px so image will stay 580px if it can become more than 580px.
`max-width: 580px;`

## Min Width Property
Element won't become more smaller than the limit specified.

The limit is 350px so image won't go smaller below 350px.
`min-width: 350px;`

## Other Font Size Units
An h1 element may have a font size assined by browser like 2em. We can go to dev tools and in computed tab. Untick show all. Font size applied to h1 will be listed as 40px. It is based on 20px that wasn't applied but 2em is used to multiply 2 to 20px so we get 40px. 1.5em can make 20px into 30px. Em is calculated based on the actual size of our element which is inherited from the parent and then multiplied by the factor in em. 1 em is equal to 16px. When browser settings is set to font size of very large, font size will become 24 and 16 * 1.2 will become 24 * 1.2 so a bigger font size if 1.2em is used. When there is a browser default that applies em to font size, it is ok to apply font size with em manually in the CSS file. 1.1em will make 16px to 18px. Em got a problem though since it inherits the previous size and increases its size.

### Rem (Root Em)
Can be used on other things aside from font size. Unit calculated based on font size. Takes the font size set by browser settings and multiplies with the specified value. Goes to root element which is html element. New. Browser support is now decent.

Browser default font size times 1.1.
`font-size: 1.1rem;`

### Em
Can be used on other things aside from font size. Unit calculated based on font size. Em inherits the previous size and multiplies the em with the previous em. Be careful when using em. There are some cases where em can be used.

1.2em is 19.2px. We got 19.2 from 16 * 1.2.
`font-size: 1.2em;`

## Viewport Units
Support is generally good but only partial support (vmax only) for Internet Explorer 11. Using position fixed and using percent values for width and height is a good alternative.

## Viewport Width
Unit always refers to viewport regardless of position value.

Same as width at 100%.
`width: 100vw;`

80% of viewport.
`width: 80vw;`

In Windows machines, 100vw is 100% of the viewport width + scrollbars.

If you don't want to display scrollbars, use width 100% instead of 100vw.

Second way is to use `overflow-x: hidden;` to body selector to hide horizontal scrollbar. `overflow-y: hidden;` hides vertical scrollbar.

Third way is using a pseudo element.
body::-webkit-scrollbar {
    width: 0
}

## Viewport Height
Unit always refers to viewport regardless of position value.

Same as height at 100%.
`height: 100vh;`

50% of viewport.
`height: 50vh;`

## Vieport Min
Looks at the width and height values. Takes the smaller from the two and adjusts its size based on the specified value.

Width becomes 80% of the smaller value.
`width: 80vmin;`

You can create overlaying elements and make them stick to the viewport.

## Viewport Max
Looks at the width and height values. Takes the bigger from the two and adjusts its size based on the specified value.

Width becomes 80% of the bigger value.
`width: 80vmax;`

You can create overlaying elements and make them stick to the viewport.

## Choosing Units
- Font Size (Root Element) - Percent value.
- Font Size - Rem (use em on child only and avoid em chains).
- Padding - Rem.
- Border - Pixel value.
- Margin - Rem.
- Width - Percent value or vw (use pixel value when using vmin or vmax).
- Height - Percent value or vh (use pixel value when using vmin or vmax).
- Top - Percent value.
- Bottom - Percent value.
- Left - Percent value.
- Right - Percent value.

## Center Elements
The auto value can be used to center elements. It only works on block level elements with width value.
`margin: auto;`

## Modal
A pop-up or overlay that appears on top or over the content of the webpage.

## JavaScript
Add `<script>` tag inside the bottom most part of the body tag of the HTML file.
`<script src="shared.js"><script>

The JavaScript file can have a short code.
`alert("This works!");`

We need to access the DOM element (what the browser makes of our HTML code).

We can access elements in the DOM.

Create a variable with `var` or `const`.

The `document` object is provided by the browser.

Use `querySelector` method to get an element. Argument is a normal CSS selector. Tag, ID, attribute or class selector or combinators can be used. `querySelector` always selects only one element (the first element the selector finds).

Get an element with anotherclass which has some parent with someclass.
`const backdrop = document.querySelector(".someclass .anotherclass");`

`const backdrop = document.querySelector(".backdrop");`

Use `console.log()` to see the element.
`console.log(backdrop);`

Object notation.
`console.dir(backdrop);`

`querySelectorAll` will get all elements with the class specified and put them in an array (node list). Index 0 is the first element.

We can see properties of the element selected with object notation `console.dir()`. `style` is one property of the element. We can see all style properties we can set for the element and their respective values. These style properties are added as inline styles.

Access style of element.
`backdrop.style.display = "block";`

## Event Listener
Add an event listener to the element we want to listen to.
```js
backdrop.addEventListener("click", function() {
    modal.style.display = "none";
    backdrop.style.display = "none";
});
```

## Query Selector Method
`const backdrop = document.querySelector(".backdrop");`

## Query Selector All Method
A combinator that selects button elements that are inside plan class element.
`const selectPlanButtons = document.querySelectorAll(".plan button");`

## Style Property
```js
const backdrop = document.querySelector(".backdrop");
const modal = document.querySelector(".modal");
const selectPlanButtons = document.querySelectorAll(".plan button");
const modalNoButton = document.querySelector("modal__action--negative");

// console.dir(backdrop);
for(let i = 0; i < selectPlanButtons.length; i++) {
    selectPlanButtons[i].addEventListener("click", function() {
        modal.style.display = "block";
        backdrop.style.display = "block";
    });
}

modalNoButton.addEventListener("click", function() {
    modal.style.display = "none";
    backdrop.style.display = "none";
});

backdrop.addEventListener("click", function() {
    modal.style.display = "none";
    backdrop.style.display = "none";
});
```

We just change the display property to block to show the element and none to hide the element.
```js
const backdrop = document.querySelector(".backdrop");
const modal = document.querySelector(".modal");
const selectPlanButtons = document.querySelectorAll(".plan button");
const modalNoButton = document.querySelector(".modal__action--negative");
const toggleButton = document.querySelector(".toggle-button");
const mobileNav = document.querySelector(".mobile-nav");

function closeModal() {
    modal.style.display = "none";
    backdrop.style.display = "none";
}

// console.dir(backdrop);
for(let i = 0; i < selectPlanButtons.length; i++) {
    selectPlanButtons[i].addEventListener("click", function() {
        modal.style.display = "block";
        backdrop.style.display = "block";
    });
}

backdrop.addEventListener("click", function() {
    mobileNav.style.display = "none";
    closeModal();
});

modalNoButton.addEventListener("click", closeModal);

toggleButton.addEventListener("click", function() {
    mobileNav.style.display = "block";
    backdrop.style.display = "block";
});
```

## Class Name Property
Removes other classes and adds only one class which is the open class which is not what we want since other classes may be in the element.
`modal.className = "open";`

## Class List Property
There are many methods that can be used aside from add method.

Add `open` class to `modal` element.
`modal.classList.add("open");`

## Property Notation
Alternative to accessing properties.

Instead of using the property `backgroundImage`, use square brackets to enter a string and use the CSS property name.
`console.dir(backdrop.style["backdround-image"]);

## Responsive Design
Designing a responsive website is normally done with a mobile first approach where we create the mobile version of the website first then on desktop next.

Responsive Design Tools
- Viewport Meta Tag (added in HTML file)
  - Adjusts webpage to device viewport.
  - We can't apply design changes. So in the mobile version, we can't change the structure of the website, add or make some things disappear.
- Media Quaeries (added in CSS file)
  - Allows us to change the design depending on the actual size. Allows us to specify the way our website is displayed. We can change anything. Not in just one size.
  - Design changes are defined by us. We can specify a unique design for the different devices.

If we only take into account the actual pixels, we won't be able to display our website correctly or in a propery way in mobile. So we need device width and automatically apply a specific pixel ratio to allow us to translate hardware pixels into software CSS pixels.
In the HTML file, we will add a meta tag as the third meta tag.

Makes the browser use the CSS pixels and not the hardware pixels.
`<meta name="viewport" content="width=device-width, initial-scale=1.0">`

We need to add this meta tag to have a mobile design to the website. We can remove this meta tag if you don't create mobile website and you don't want to show mobile website to the user then remove this meta tag but it is not recommended or good practice. But we want a responsive website and a website that looks good on mobile so add this meta tag.

The `viewport` attribute in `name` means to target viewport.

With `content` attribute, we can set width of our page on the viewport to the width of the device. We can tell the browser our device is a smaller device which is a mobile device and that it should apply pixel ratio conversion because otherwise we would have the problem where the browser has the look at the amount of hardware pixels it has and is not aware that we have a smaller device and displays the entire website.

`initial-scale` sets the zoom level we have. `1.0` means we have a default value and it means no zoom applied.

`<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">`

`yes` is default value to `user-scalable` means it is possible to zoom in. `no` means zooming in is not possible.

`<meta name="viewport" content="width=device-width, initial-scale=1.5, maximum-scale=2.0">`

`maximum-scale` restricts the max zoom in.

`<meta name="viewport" content="width=device-width, initial-scale=1.5, maximum-scale=2.0, minimum-scale=1.2">`

`minimum-scale` restricts max zoom out. `1.0` value is the value of not having a zoom in at all.

### My Device IO
`mydevice.io` contains device sizes.

## Media Queries
We specify the condition like in an if statement. Then if the width of the browser or viewport because of the device is equal or greater than 40rem or 640 pixels, apply the style inside the media query. Media queries will contain style for desktop version website. We can change any property in media queries.
```css
#product-overview h1 {
    color: white;
    font-family: "Anton", sans-serif;
    position: absolute;
    bottom: 5%;
    left: 3%;
    font-size: 1.6rem;
}

@media(min-width: 40rem) {
    #product-overview h1 {
        font-size: 3rem;
    }
}
```

We can add more selectors in media queries.
```css
#product-overview h1 {
    color: white;
    font-family: "Anton", sans-serif;
    position: absolute;
    bottom: 5%;
    left: 3%;
    font-size: 1.6rem;
}

@media(min-width: 40rem) {
    #product-overview {
        height: 40vh;
    }

    #product-overview h1 {
        font-size: 3rem;
    }
}
```

The image is positioned in left 10% and bottom 70% but it will change in media query.
```css
#product-overview h1 {
    color: white;
    font-family: "Anton", sans-serif;
    position: absolute;
    bottom: 5%;
    left: 3%;
    font-size: 1.6rem;
}

@media(min-width: 40rem) {
    #product-overview {
        height: 40vh;
        background-position: 50% 25%;
    }

    #product-overview h1 {
        font-size: 3rem;
    }
}
```

Change `min-width` to `max-width` when using a desktop first approach.

Media query should only kick in where max width of viewport is equal or smaller than the specified value.
```css
@media(max-width: 40rem) {
    /* code here */
}
```

We can add multiple media queries below each other.
We can specify different behaviors for different viewport sizes. Even if the other media queries are at the bottom, they won't overwrite the other conditions as long as there is no two exactly the same conditions. Order is important though so the small screen size condition comes first then desktop and then last is large devices.
`60rem` is for very large devices so second border. Mobile, desktop and then large devices.
```css
#product-overview h1 {
    color: white;
    font-family: "Anton", sans-serif;
    position: absolute;
    bottom: 5%;
    left: 3%;
    font-size: 1.6rem;
}

@media(min-width: 40rem) {
    #product-overview {
        height: 40vh;
        background-position: 50% 25%;
    }

    #product-overview h1 {
        font-size: 3rem;
    }
}

@media(min-width: 60rem) {
    #product-overview {
        height: 50vh;
        background-position: 50% 25%;
    }

    #product-overview h1 {
        font-size: 5rem;
    }
}
```

Both width and height limits should be satisfied in order to apply changes.
```css
@media(min-width: 40rem) and (min-height: 60rem) {
    #product-overview {
        height: 40vh;
        background-position: 50% 25%;
    }

    #product-overview h1 {
        font-size: 3rem;
    }
}
```

We can also specify the orientation. `landscape` is the other value.

Don't use portrait value if you want the website to look good in desktop also. Just use min-height.
```css
@media(min-width: 40rem) and (orientation: portrait) {
    #product-overview {
        height: 40vh;
        background-position: 50% 25%;
    }

    #product-overview h1 {
        font-size: 3rem;
    }
}
```

With comma separated list, we can make it so that if any one of the two conditions are met, apply the code.
```css
@media(min-width: 40rem), (orientation: landscape) {
    .plan__list {
        width: 100%;
        text-align: center;
    }

    .plan {
        display: inline-block;
        width: 30%;
        vertical-align: middle;
        min-width: 13rem;
        max-width: 25rem;
    }

    .plan--highlighted {
        box-shadow: 2px 2px 2px 2px rgba(0, 0 , 0, 0.5);
    }
}
```

## Advanced Attribute Selectors

Select elements with the type attribute.
```css
[type] {
    color: red;
}
```
```html
<input type="text">
```

Select elements with the specific value in its attribute.
```css
[type="email"] {
    color: red;
}
```
```html
<input type="email">
```

Select elements with the specific value in attribute when the attribute got a set of values by using a tilde or `~`.
```css
[lang~="en-us"] {
    color: red;
}
```
```html
<p lang="en-us en-gb">Hi!</p>
```

Select elements with an attribute that got a specific value or the value is the starting value and it can be followed by anything else by using the pipe or `|`.
```css
[lang|="en"] {
    color: red;
}
```
```html
<p lang="en-us">Hi!</p>
```

Select elements with the specific value as the starting part or prefix by using `^`.
```css
[href^="#"] {
    color: red;
}
```
```html
<a href="#all">Link</a>
```

Select elements with the specific attribute value as the end part or suffix by using `$`.
```css
[href$=".de"] {
    color: red;
}
```
```html
<a href="ab.de">Link</a>
```

Select elements with the specified attribute value and it can be followed before and after by anything. Specified value can be the first part of the value and then followed by anything else. `*` is used.
```css
[src*="cdn"] {
    color: red;
}
```
```html
<img src="i.cdn.com">
```

Adding `i` will mean even uppercase or mixed combinations will be included and not just lowercase specified attribute value when selecting elements with the specified value.
```css
[src*="cdn" i] {
    color: red;
}
```
```html
<img src="i.CDN.com">
```

Select checkbox element.
```css
.signup-form input[type="checkbox"] {
    display: inline-block;
}
````
```html
<input type="checkbox" id="agree-terms">
```

Another way to select checkbox.
```css
.signup-form input[id*="terms"] {
    display: inline-block;
}
```
```html
<input type="checkbox" id="agree-terms">
```

There are a lot of ways to select the label element. We can use the for attribute and use attribute selector and use `terms` as value.
```html
<label for="agree-terms">Agree to
    <a href="#">Terms &amp; Conditions</a>
</label>
```

Second selector is about selecting labels that are directly after an input with `terms` as value in its attribute.
```css
.signup-form input[id*="terms"],
.signup-form input[id*="terms"] + label {
    display: inline-block;
}
```

## :not()
Select all input except those that got `checkbox`.
```css
.signup-form input:not([type="checkbox"]),
.signup-form select {
    border: 1px solid #ccc;
    padding: 0.2rem 0.5rem;
    font: inherit;
}
```

`:not` can be used on `:focus`.

`:focus` is when input is current input.
```css
.signup-form input:not([type="checkbox"]):focus,
.signup-form select:focus {
    outline: none;
    background: #d8f3df;
    border-color: #2ddf5c;
}
```

## Validation
Validation should be done in server side. It can be done in client side or browser with JS but client can be tricked so don't do that.
If we want to tell the user the input is invalid, we add a class. We are hard coding the class though.

Select an input element that is invalid.
```css
.signup-form input.invalid,
.signup-form select.invalid {
    border-color: red;
    background: rgb(250, 172, 172);
}
```
```html
<input type="email" id="email" class="invalid">
```

HTML and CSS offer a more elegant way to do this.

Select any element inside the form.
```css
.signup-form input.invalid,
.signup-form select.invalid,
.signup-form :invalid {
    border-color: red;
    background: rgb(250, 172, 172);
}
```

Because of `:not`, it will apply grey border in a higher priority because it is more specific.
```css
.signup-form input:not([type="checkbox"]),
.signup-form select {
    border: 1px solid #ccc;
    padding: 0.2rem 0.5rem;
    font: inherit;
}
```
The solution is to use a long rule or to use important on red border instead since parsing the long rule is bad for performance.
```css
.signup-form input.invalid,
.signup-form select.invalid,
.signup-form :invalid,
.signup-form input:not([type="checkbox"]):invalid {
    border-color: red;
    background: rgb(250, 172, 172);
}
```

```css
.signup-form input.invalid,
.signup-form select.invalid,
.signup-form :invalid {
    border-color: red !important;
    background: rgb(250, 172, 172);
}
```

You can use `required` attribute in HTML element. If field is empty they will be red but that is not good to see red right away.

There is also `:valid`.

`:invalid` is not supported in Edge and IE.

Button like form elements got some browser defaults so using `inherit` will make inheritance take priority instead.

We can add `disabled` to HTML elements.

Select button elements with disabled.
```css
.button[disabled] {
    
}
```

This is wrong since we will select all elements with disabled that are inside a button element.
```css
.button [disabled] {
    
}
```

If more styles are in hover effects, overwrite them in `.button[disabled]` since it takes higher priority.
```css
.button[disabled] {
    cursor: not-allowed;
    border: #a1a1a1;
    background: #ccc;
    color: #a1a1a1;
}
```

```html
<button type="submit" class="button" disabled>Sign Up</button>
```

## Check Fonts
Check which fonts are in which OS by default.
[cssfontstack](https://www.cssfontstack.com/)

## Font
400 is regular
700 is bold

Import:
```css
@import url('https://fonts.googleapis.com/css2?family=Anton&family=Montserrat:ital,wght@0,100..900;1,100..900&family=Roboto:ital,wght@0,100..900;1,100..900&display=swap');
```

or

```css
@import url("https://fonts.googleapis.com/css2?family=Roboto:100i,400,900");
@import url("https://fonts.googleapis.com/css2?family=Anton");
@import url("https://fonts.googleapis.com/css2?family=Montserrat:400,700");
```

## Font Style Property
```css
font-style: italic;
```

## Add Fonts Manually
Add the font file inside the folder where the CSS file will use it.
Change font file and name in URL to small letter as first letter for IE browsers.
```css
@font-face {
    font-family: "AnonymousPro";
    src: url("anonymousPro-Regular.ttf");
}

@font-face {
    font-family: "AnonymousPro";
    src: url("anonymousPro-Bold.ttf");
    font-weight: 700;
}
```
Specify the font weight for the bold version to differentiate it. Bold version will be used when font weight is changed to 700.

## Add Format Info
We can add additional info about format. Not required but just to make it complete.
```css
@font-face {
    font-family: "AnonymousPro";
    src: url("anonymousPro-Regular.ttf") format("truetype");
}

@font-face {
    font-family: "AnonymousPro";
    src: url("anonymousPro-Bold.ttf") format("truetype");
    font-weight: 700;
}
```

## Font Formats
True Type Format got good browser compatibility.
WOFF is compressed True Type / Open Type font. Good for performance since it means smaller size. Font size can be big.


We need one of the three but if we want to have faster performance, then the woff2 file should be added but it don't have good browser compatibility.

Embedded font family.
```css
@font-face {
    font-family: "AnonymousPro";
    src: url("anonymousPro-Regular.woff2") format("woff2"),
    src: url("anonymousPro-Regular.woff") format("woff"),
    src: url("anonymousPro-Regular.ttf") format("truetype");
}
```

## Font Variant Property
```css
font-variant: small-caps;
```

## Font Stretch Property
Each stretch level has to be part of a font face which isn't true for all fonts
```css
.testimonial__text {
  margin: 0.2rem;
  font-stretch: ultra-condensed;
}
```

## Letter Spacing
Increase space between letters. Needs length as value which can be px or rem.
```css
.testimonial__text {
  margin: 0.2rem;
  letter-spacing: 5px;
}
```

## White Space Property
Changes the behavior of whitespace in the text.
```css
.testimonial__text {
  margin: 0.2rem;
  white-space: normal;
}
```

Text won't adapt to viewport size and will go outside of viewport.
```css
.testimonial__text {
  margin: 0.2rem;
  white-space: nowrap;
}
```

If we add a paragraph not with p element in HTML file but with newline, it will be displayed as new paragraph with indentation.
```css
.testimonial__text {
  margin: 0.2rem;
  white-space: pre;
}
```

```css
.testimonial__text {
  margin: 0.2rem;
  white-space: pre-wrap;
}
```

```css
.testimonial__text {
  margin: 0.2rem;
  white-space: pre-line;
}
```
## Line Height Property
Sets the height of content. Line height depends on the font family when `normal` or default value is used but not if value is used is `2` or similar. Pixels and percent values are ok to use. Percent value is not recommended to be used but just numbers like `2` because percent can sometimes mean font size of parent inherited.
```css
.package__info {
    padding: 1rem;
    border: solid 1px #0e4f1f;
    font-size: 1.2rem;
    color: #0e4f1f;
    background: white;
    font-family: "AnonymousPro", sans-serif;
    font-weight: 700;
    line-height: 1;
}
```

2 as value is bigger.
```css
.package__info {
    padding: 1rem;
    border: solid 1px #0e4f1f;
    font-size: 1.2rem;
    color: #0e4f1f;
    background: white;
    font-family: "AnonymousPro", sans-serif;
    font-weight: 700;
    line-height: 2;
}
```

```css
.package__info {
    padding: 1rem;
    border: solid 1px #0e4f1f;
    font-size: 1.2rem;
    color: #0e4f1f;
    background: white;
    font-family: "Montserrat", sans-serif;
    font-weight: 700;
    line-height: normal;
}
```

## Text Shadow Property
Add shadow behind text. First value is offset to x axis and the second value is offset to y axis. Offset can be `0` as value.
`text-shadow: 5px 5px;`

Third value is blur and fourth is color.
`text-shadow: 2px 2px 7px rgb(185, 180, 180);`

## Font Display Property
Fonts added using `@font-face` can be affected by `font-display` in terms of performance.
Values:
- swap (block period is n/a while swap period is infinite)
- block (block period is short while swap period is infinite)
- fallback (block period is very short while swap period is short and and fallback will be used if no swapping happens)
- optional (block period is very short and no swap period because the browser decides what to do)
- auto (default value and lets the browser make the entire decision)

If we don't set anything, default value will be used.

Most browsers choose block (auto is set by default so browsers then choose block).

Browser compatibility is bad.

## Flexbox
We need `display` to have a value of `flex` to make the element which is a parent into a flexbox container and the children will become flex items.

We can apply properties to the parent or flexbox container which are:
- `flex-flow`
- `justify-content`
- `align-content`
- `align-items`

The properties that can be applied to the children or flex items are:
- `order`
- `flex`
- `align-self`

Use flex value to the container's display property to turn it into a flex container. Height of flex container will be decided by the flex item or child that got a specific height. Using `flex` value automatically applies two properties. `flex-direction: row` and `flex-wrap: nowrap` default values.
`display: flex;`

Using a different value instead of `flex` value will change the behavior of the flex container to use a fixed width but height is still defined by the element with specific height.
`display: inline-flex`

## Flex Wrap Property
Default value is `nowrap`.

Elements will move to the next line when there is not enough space in the flex container or parent container. The flex container will change its height to make space for the new line.
`flex-wrap: wrap;`

The order is reversed and items without space will go to the other direction to get space and the items are aligned to bottom instead of top.
`flex-wrap: wrap-reverse;`

## Flex Direction Property
`row` is default value and makes elements be aligned in a row. `column` will make items to be placed one line after another like block level elements and their width depends on available space if not defined and elements with defined width will only take the specific width.

Main axis starts from top left to top right. Cross axis starts from top left to bottom left.
`flex-direction: row`

Reversed row direction. Main axis starts from top right to top left. Cross axis starts from top right to bottom right.
`flex-direction: row-reverse;`

Main axis starts from top left to bottom left while cross axis goes to top left to top right.
`flex-direction: column`

Reversed column direction. Main axis is bottom left to top left while cross axis is bottom left to bottom right.
`flex-direction: column-reverse;`

## Flex Flow Shorthand
`flex-flow: row wrap;`

## Align Items Property
Max height of flex items will depend on the tallest element. An item with defined height can be smaller.
`align-items: stretch;`

Height of items will only be what the content needs unless their height is specified. Items will be in center.

Changes items to be on the center of cross axis whether `row` or `column` is used.
`align-items: center;`

When `column` is used and `flex-start` is added, items will start from left most of container.
```css
flex-direction: column;
flex-wrap: wrap;
align-items: flex-start;
```

`flex-end` is for placing items to right or end of cross axis with `column`.

`row` and `flex-end` means items are closer to bottom part as a row.
`baseline` is a value that will align items based on the content's baseline.

## Justify Content Property
Centers items along the main axis because if there is no value, items will be closer to left side.
```css
flex-direction: row;
flex-wrap: wrap;
align-items: center;
justify-content: center;
```

When `column` is used, it will center items to main axis.
```css
flex-direction: column;
flex-wrap: wrap;
align-items: center;
justify-content: center;
```

Items will be closer to bottom of main axis.
```css
flex-direction: column;
flex-wrap: wrap;
align-items: center;
justify-content: flex-end;
```

## Align Content Property
Defines the behavior along the cross axis when our elements don't fit in one line.
The space between items. Can be seen when items don't fit in one row and wrap on two or more lines.
`align-content: center;`

`align-content: flex-start;`

Items will be in top part but items in next line will be at the bottom most part.
`align-content: space-between`

There are more values for this property.

## Order Property
Default value is `0`.

Changes item to go to last part.
`order: 1;`

Make item be in front of other items or first. `-2` also works.
`order: -1;`


## Align Self Property
When used with `row`, item will be placed up of cross axis.
`align-self: flex-start;`

Put item to end of cross axis.
`align-self: flex-end;`

There are more values for this property.

## Flex Grow Property
Default value is 0. 0 value means item won't grow in size if there's available space. Use with `nowrap` because with `wrap` the item will occupy the whole of next line. Item can grow even with specified width.

Item will grow in size.
`flex-grow: 1;`

If there is an item with 1 in value and another in 2 or 4, the higher value will occupy more space than 1 in value.
`flex-grow: 4`;

## Flex Shrink Property
Default value is 1 which lets items shrink.
`flex-shrink: 1;`

Item can't shrink than the defined width.
`flex-shrink: 0;`

When one item got a value of 1 and the other got a value of 4, the higher value 4 will become more smaller when being shrinked.
`flex-shrink: 4;`

## Flex Basis Property
Overrides `height` and `width` depending on where the main axis is. Default value is auto which would apply the fallback `width` or `height`.

When `flex-basis` is used and `row` is used, `flex-basis` will override `width`.

If `column` is used then `height` will become the height when `flex-basis` is auto since main axis starts from top left to bottom left.

`flex-basis: 300px;`

`flex-basis: auto;`

Percent values can be used. Use `10%` width or height of flex container's width or height.
`flex-basis: 10%;`

## Flex Shorthand Property
`0` is default value for flex grow. `1` is default value for flex shrink. `auto` is default value for flex basis.
`flex: 0 1 auto`

## Grid
Grid can be created with explicitly specifying all parts of it or only explicitly specifying some parts of it while the other direct child elements will take new rows. Not specifying anything explicitly also works and implicit grid will be created with automatically created rows which can be controlled.

Elements that are not part of the document flow (fixed and absolute) will not be part of the grid. Direct children of the container will become new rows. `auto` is default size of these rows. Cells will be as big as its content needs to be or its neighbor might need to be bigger.
Turns the element container into a grid container. Default grid is it will create one column with as many rows as its number of children elements. Only for direct children and not for nested children of grid items.
`display: grid;`

Using Firefox dev tools, click on the element and it will display an icon in `display` when `grid` is used. It will show lines. Click layout in dev tools and it can be customized.

## Grid Template Columns Property
Creates three rows by specifying their widths. Percent and rem or em values can be used. Third rows will occupy 20% of the grid container's space.
`grid-template-columns: 200px 150px 20%;`

Fraction value can be used. Take the remaining space from 100% - 20% - 200px - 150px. Then if we have more than one column with the fraction unit, it would split the remaining space between all columns with fraction and the number indicates relation.
`grid-template-columns: 200px 150px 20% 1fr;`

Take the space from 100% - 20% - 200px. 2fr will get more space than 1fr space from the remaining space. Fraction columns will both get space.
`grid-template-columns: 200px 2fr 20% 1fr;`

Solid lines in the dev tools guide are start or end of grid.

Auto can be used for columns and auto means column will take the size only needed to fill the available space.
```css
grid-template-columns: 200px 5rem 20% auto;
grid-template-rows: 5rem auto;
```

To get four columns that are equally sized.
`grid-template-columns: 25% 25% 25% 25%;`

Creates 16 columns.
`grid-template-columns: repeat(4, 25% 25% 25% 25%);`

Creates 4 columns.
`grid-template-columns: repeat(4, 25%);`

Pattern can be px, rem or not one value instead of percent value.

Adding a name to column lines. There will be a start and end for each column.
`grid-template-columns: repeat(4, [col-start] 25% [col-end]);`

We can use name only and no `-start` or `-end`. Tthis is placed in an item.
`grid-area: hd;`

And we used a name `hd` that ends with `-start` or `-end`.
Automatically created grid areas.
```css
grid-template-columns: [hd-start] repeat(4, [col-start] 25% [col-end]) [hd-end];
grid-template-rows: [hd-start] 5rem  [hd-end row-2-start] minmax(10px, auto) [row-2-end row-3-start] 100px [row-3-end];
```


## Grid Template Rows Property
Add two rows.
`grid-template-rows: 5rem 2.5rem;`

If we have many items and the don't fit the rows, they will create a new row with defaults.

Auto as value means item will only be as high as it needs to be able to fill the available space.
```css
grid-template-columns: 200px 2fr 20% 1fr;
grid-template-rows: 5rem auto;
```

First argument for `minmax` is minimum height and second argument is maximum height.
Set range of size. Any value other than px can be used like percent, fraction, auto or rem.
`grid-template-rows: 5rem minmax(10px, 200px) 100px;`

Add name to line number by using `[]`.

First horizontal line will have a name. `span` can't be used because it is a reserved keyword.
`grid-template-rows: [row-1-start] 5rem minmax(10px, auto) 100px;`

Use whitespace to separate names for the same line number.
`grid-template-rows: [row-1-start] 5rem  [row-1-end row-2-start] minmax(10px, auto) 100px;`

Add name.
`grid-template-columns: [hd-start] repeat(4, [col-start] 25% [col-end]) [hd-end];`

## Grid Column Start Property
Make the item start at line 3. First line is the line where the grid starts in the left side. Second line is where first column ends and so on. Dev tools can show the line numbers.
`grid-column-start: 3;`

## Grid Column End Property
Make item end at a line 5. By default it will span one cell. Next element will be on new row.
`grid-column-end: 5;`

Item will span 2 cells. Use `span` instead of using line numbers. We can't span more if there's not enough columns or rows. `span 1` is default value.
```css
grid-column-start: 3;
grid-column-end: span 2;
```

Make item span the whole row. `-1` just means to start counting from the other side so line #1 from the end side. `-2` can also be used.
```css
grid-column-start: 1;
grid-column-end: -1;
```

We can make cells overlap. DOM order is important. The one after is on top. Z index can be changed in grid even if no absolute position is set. `auto` in z index is zero. Use a high z index to put item on top.

## Grid Row Start Property
Set starting line of item to line 1.
`grid-row-start: 1;`

## Grid Row End
Set end of item to be at line 3.
`grid-row-end: 3;`

## Grid Column Shorthand
First value is start value. Second value is end value. Use `/` to separate the two values.

Start is `1` and end is `-1`.
`grid-column: 1 / -1;`

Start is `1` and end is `-1` and two properties are used.
```css
grid-column-start: 1;
grid-column-end: -1;
```

Since we have repeat function for columns, they have the same names so we can say the second occurence of columns so `2` after `col-start` which is starting point. The space will end at third or `3` `col-end`.
`grid-column: col-start 2 / col-end 2;`

## Grid Row Shorthand
Name can be used for start and `span` can be used as end.
`grid-row: row-2-start / span 1;`

Set start and end with two properties.
```css
grid-row-start: row-2-start;
grid-row-end: span 1;
```

## Grid Area Property
Order of values is important. First is grid row start. Second is start of column. Third is grid row end. Fourth is grid column end.
`grid-area: row-1-start / 2 / row-2-end / span 3;`

Same as shorthand but use four properties.
```css
grid-column-start: 2;
grid-column-end: span 3;
grid-row-start: row-1-start;
grid-row-end: row-2-end;
```

We can use name of cells.
`grid-area: header;`

## Grid Column Gap Property
Defines gaps between columns. Placed inside container. Line numbers won't change. No additional line numbers will be added. One element can still overlap multiple columns. Gaps won't disturb those elements.
`grid-column-gap: 20px;`

## Grid Row Gap Property
Defines gaps between rows. Placed inside container.
`grid-row-gap: 10px;`

## Grid Gap Shorthand
Row gap is first value. Column gap is second value. Order is important.
`grid-gap: 10px 20px;`

Both row gap and column gap will be `10px`.
`grid-gap: 10px`

Same as shorthand but uses two properties.
```css
grid-column-gap: 20px;
grid-row-gap: 10px;
```

## Grid Template Areas
Placed in container. Assign names to cells. Use a space and new double quotes for new string when it is a new line or row. Don't omit any cell. The number of cells should match the names.
```css
grid-template-areas: "header header header header"
    "side side main main"
    "footer footer footer footer";
```

Use `.` when not putting a label or making it empty.
```css
grid-template-areas: "header header header header"
    ". . main main"
    "footer footer footer footer";
```

When grid area is used, DOM order is not respected anymore so other items will fill up available cells.

## Fit Content Function
Takes an argument which is default size. When content needs small space, it will use the default size. If it needs big space, it will take only what it needs.

Makes row have a minimum size but also not bigger than its content.
`grid-template-rows: 3.5rem auto fit-content(8rem);`

## Justify Items Property
Placed on container. By default, items will stretch vertically and horizontally. Default value is `stretch`. Position items within their rows.

Position items in their areas to be centered.
`justify-items: center;`

Position items to start or left depending on read direction of browser.
`justify-items: start;`

Position items to end or right depending on read direction of browser.
`justify-items: end;`

## Align Items Property
Placed on container. Default value is `stretch`.

Center items within column.
`align-items: center;`

Items will be at start or top.
`align-items: start;`

Items will be at end or bottom.
`align-items: end;`

## Justify Content Property
Placed on container. Positions the entire grid on the x axis.

Centers grid in the container area. `start`,  `end` and `stretch` are also values that places grid in start / left or end / right or start which have no stretch effect because no overriding happens on row and column sizes. `start` is default value.
`justify-content: center;`

## Align Content Property
Placed on container. Positions grid on the y axis.
`align-content: center;`

Values:
- `center` - Centers grid.
- `start` - Default value.
- `end` - Positions to end or bottom.

## Justify Self Property
Positions item in the x axis.
`justify-self: center;`

## Align Self Property
Positions item in the y axis.
`align-self: center;`

## Responsive Grid
We can combine media queries with grid.
```css
@media(max-width: 40rem) {
    .container {
        grid-template-columns: [hd-start] repeat(4, [col-start] 20% [col-end]) [hd-end];
        grid-template-rows: [hd-start] 5rem [hd-end row-2-start] minmax(10px, 20rem) [row-2-end row-3-start] 150px [row-3-end row-4-start] 100px [row-4-end];
        grid-template-areas: "header header header header"
            "main main main main"
            "side side side side"
            "footer footer footer footer";
    }
}
```

## Grid Auto Rows
Placed in container. Default value is auto which means size will be auto. We can create style for automatically created rows.
`grid-auto-rows: auto;`

Rows will be bigger.
`grid-auto-rows: 30rem;`

Minimum can be set. Not equally sized.
`grid-auto-rows: minmax(8rem, auto);`

## Grid Auto Flow
Placed in container. Defines where new elements will be added. `row` is default value.
`grid-auto-flow: column;`

## Grid Auto Columns
Set width of columns.
`grid-auto-columns: 5rem;`

## Auto-fill
Helper value that ensures to fill the current row with as many items and wrap and enter a new row.
`grid-template-columns: repeat(auto-fill, 15rem);`

## Auto-fit
Behaves like `auto-fill` but also centers. Good to use when there's not enough items to fit the entire row.
`grid-template-columns: repeat(auto-fit, 10rem);`

## Dense
Works even if `column` is used. Makes items take empty space they will normally not take because of DOM order. Not good to use for those with screen readers because items will be read in DOM order instead of visual order.
`grid-auto-flow: row dense;`

`nth-of-type` is used in `.quote:nth-of-type(2)` to get the second item which is a quote.

```css
.container {
    margin: 20px;
    display: grid;
    grid-template-columns: repeat(3, 10rem);
    grid-template-rows: 20rem;
    justify-content: center;
    grid-gap: 1.5rem;
    grid-auto-rows: minmax(8rem, auto);
    grid-auto-flow: row dense;
    grid-auto-columns: 5rem;
}

.quote {
  border: 1px solid #fa923f;
  background: #ffbd87;
  font-family: sans-serif;
  padding: 1rem;
  border-radius: 5px;
}

.quote:nth-of-type(2) {
  grid-column: span 2;
}

.quote--featured {
  border: #ff4213;
  background: #ff9f87;
  grid-column: span 2;
}
```

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>CSS Course</title>
    <link rel="stylesheet" href="main.css">
</head>
<body>
    <div class="container">
        <div class="quote quote--featured">Get all of Max' courses, they really are the best!</div>
        <div class="quote">Don't cry because it's over, smile because it happened.</div>
        <div class="quote">I'm selfish, impatient and a little insecure. I make mistakes, I am out of control and at times hard to handle. But if you can't handle me at my worst, then you sure as hell don't deserve me at my best.</div>
        <div class="quote">Be yourself; everyone else is already taken.</div>
        <div class="quote">So many books, so little time.</div>
        <div class="quote">Two things are infinite: the universe and human stupidity; and I'm not sure about the universe.</div>
    </div>
</body>
</html>
```

## Transform Property
3D transformations can be added with z axis. We can move elements visually but hardware accelerated. Keeps normal element in document flow. Not for element with `absolute` in `position`.

Rotate around the center of the element. Accepts an argument which is degrees.
`transform: rotateZ(45deg);`

Negative degrees will rotate to the other direction.

## Transform Origin Property
Change point where element will be rotated from. Default value is center.
`transform-origin: center;`

Top left corner will stay in place while the other part of element is rotated.
`transform-origin: left top;`

We can use pixels or rem value to move the origin into the element.

Same as top left.
`transform-origin: 0 0;`

Move to right and down by 1 rem from top left corner.
`transform-origin: 1rem 1rem;`

Percent value is ok to be used.

Position is at center.
`transform-origin: 50% 50%;`

Move it in 25% and down 50%.
`transform-origin: 25% 50%;`

## Translate Function
Using top or right can move an element for absolute. If element isn't positioned as absolute but static. Margin can be used in a hacky way or use relative position to use top and right. Element that is rotated will also move downward when it is moved to the right because it is angled movement. Both got hardware acceleration.

Move element in x axis. The units rem, pixel, em or percent value.
`translateX()`

Move to right.
`transform: rotateZ(45deg) translateX(1rem);`

Move in y axis. Negative values can be used.
`transform: rotateZ(45deg) translateX(2rem) translateY(-1rem);`

## Skew Function
Takes degrees as value. Can take negative values.

If one value is used and no axis is placed, it will modify x axis.
`transform: skew(20deg);`

Image will turn into a distorted image where it is like top left corner and top right corner were pulled to left.
`transform: skewX(20deg);`

Image will turn into a distorted image where it is like top left corner and bottom left corner were pulled to top.
`transform: skewY(20deg);`

## Scale Function
Can scale in three axis. Takes a normal integer value. Default value is 1. A value of `0.5` means image will shrink.

`2` means two times the normal size.

Both x and y axis will be set.
`transform: skew(-20deg) scale(2);`

One axis changed in scale means aspect ratio won't be kept.

Stretch image in x axis.
`transform: skew(-20deg) scale(1.2);`

## Rotate Shorthand
By default, rotate function rotate around the z axis.
`transform: rotate(45deg) translateX(3.5rem) translateY(-1rem);`

## Translate Shorthand
By default, translate function moves element in x axis.
`transform: rotate(45deg) translate(3.5rem);`

Second argument is y axis.
`transform: rotate(45deg) translate(3.5rem, -1rem);`

## Skew Shorthand
Default is x axis.
`transform: skew(20deg);`

Second argument is y axis.
`transform: skew(20deg, 20deg);`

## Scale Shorthand
Value in scale will be both for x and y.
`transform: skew(-20deg) scale(1.4);`

## Rotate Function
Rotate in x axis.
`transform: rotateX(0deg);`

Rotate in y axis.
`transform: rotateX(0deg) rotateY(80deg);`

## Perspective Function
Use pixel or rem as value.

The lower the value, the close we are to the element.
`transform: perspective(100px) rotateX(0deg) rotateY(80deg);`

`transform: perspective(1px) rotateX(0deg) rotateY(80deg);`

`transform: perspective(1000px) rotateX(0deg) rotateY(80deg);`

## Perspective Property
It is like distance from element. Apply to parent element and all child elements will have the same perspective unlike perspective function which will give each element its own perspective but can lead to weird effects. Instead of using perspective function, use perspective property.
`perspective: 1000px;`

## Perspective Origin Property
Put in parent element. Change angle of perspective.

`right` value means we are looking from the right.
`perspective-origin: right;`

`perspective-origin: left;`

Move the perspective center to the right by 100 pixels.
`perspective-origin: 100px;`

`perspective-origin: 500px;`

## Translate Z Function
Makes element bigger with higher value.
`transform: translateX(1rem) translateZ(10rem);

Make element small.
`transform: translateX(1rem) translateZ(-10rem);`

Make element small. If angle is change or perspective, it will be a different angle.
`transform: translateZ(-100rem);`

Z index is not changed even if translate z is used.

## Transform Style Property
Added on container. Default value is flat.
`transform-style: flat;`

Preserve 3d position of elements.
`transform-style: preserve-3d;`

## Backface Visibility
Don't show element when flipped and back of it can be seen.
`backface-visibility: hidden;`

Default value.
`backface-visibility: visible;`

## Opacity Property
When set to 0, doesn't remove element from document flow but still hides it. Use transform instead of top if animating will be done on element because it is watchable and hardware accelerated.
`opacity: 0;`

## Transition Property
First value is what element you want to watch. It can be all. Duration is next value. Open and close will have animations.
`transition: all`

`transition: opacity 0.5s, transform`

`ms` can be used.
`transition: opacity 500ms, transform`

Animate one.
`transition: opacity 200ms`

Animate two must be separated with `,`.
`transition: opacity 200ms, transform 500ms`

`ease-out` will make speed slower for opacity within the duration of animation.
`transition: opacity 200ms ease-out, transform 500ms ease-out;`

`ease-in` means it will start slower and end faster within the duration of animation.

Nothing will happen in the first one second because of delay.
`transition: opacity 200ms ease-out 1s, transform 500ms ease-out 1s;`

Search for CSS easing functions to find easings.net to see different start and end transitions. Some can start slow and end fast.

## Keyframes
Keyframe with `wiggle` name. Name can be anything. There is a from state and to state.

We can add any properties but not all properties can be animated because starting value will transition to the next value. It may sometimes jump to the next value instantly.
```css
@keyframes wiggle {
    from {
        transform: rotateZ(0);
    }
    to {
        transform: rotateZ(10deg);
    }
}
```

Using percent values is the same as having a start and end state.
```css
@keyframes wiggle {
    0% {
        transform: rotateZ(-10deg);
    }
    100% {
        transform: rotateZ(10deg);
    }
}
```

Adding keyframes can be any percent value.
```css
@keyframes wiggle {
    0% {
        transform: rotateZ(0deg);
    }
    50% {
        transform: rotateZ(-10deg);
    }
    100% {
        transform: rotateZ(10deg);
    }
}
```

The transform property will be overwritten so to maintain the previous transform, set it as constant if that has been applied.
```css
@keyframes flip-customer {
  0% {
    transform: rotateY(0) skew(20deg);
  }
  50% {
    transform: rotateY(160deg) skew(20deg);
  }
  100% {
    transform: rotateY(360deg) skew(20deg);
  }
}
```

## Animation Property
Duration and delay values should be in order but the rest can be in any order. Use the name of keyframe, second argument is duration, third is delay before starting the animation and then number of iterations and last is if we to start the next iteration with reverse animation.

`reverse` is another value other than `alternate` which will start with end state and then first state. There is also `alternate-reverse`.
`animation: wiggle 200ms 3s 8 alternate;`

`forwards` is fill state. It is if animation state properties set should apply after animation or not. `forwards` means to keep the final result or properties in last keyframe. `backwards` means keep starting state which should be different from normal state of element to see its effects.
`animation: wiggle 200ms 3s 8 alternate forwards;`

Remove `alternate` to see effect.
`animation: wiggle 200ms 3s 8 forwards;`

Apply first keyframe after animation.
`animation: wiggle 200ms 3s 8 alternate backwards;`

Start with first keyframe and and apply final keyframe after animation.
`animation: wiggle 200ms 3s 8 both;`

`forwards` is normal value because we want to apply final keyframe after animation.

`none` is default value.
`animation: wiggle 200ms 3s 8 none;`

The start state of an animation can be different from the state of element. An element may have a green background and start state of animation can be a red background.

animation: NAME DURATION DELAY TIMING-FUNCTION ITERATION DIRECTION FILL-MODE PLAY-STATE;

`animation: wiggle 200ms 1s ease-out 8 alternate forwards running;`

Timing functions: ease-out, ease-in, linear, cubic-bezier().

We can listen to three animation events.
```js
ctaButton.addEventListener("animationstart", function(event) {
    console.log("Animation started", event);
});

ctaButton.addEventListener("animationend", function(event) {
    console.log("Animation ended", event);
});

ctaButton.addEventListener("animationiteration", function(event) {
    console.log("Animation iteration", event);
});
```

## CSS Modules
CSS is split up in modules like media queries, selectors, animations, etc.

## CSS Variables
Used for a value that is being reused a lot of times.
```css
.el1 {
    color: #fa923f;
}

.el2 {
    color: #fa923f;
}

.el3 {
    color: #fa923f;
}
```

`:root` selects the entire document.

Last one is a fallback color when the variable won't work because of an import being forgotten where the variable is defined. This is not a fallback when variables isn't supported for browsers because they won't understand var function in the first place. Variables can be used on colors and other units like rem. `--` is important in making variables.
```css
:root {
    --my-color: #fa923f;
}

.el1 {
    color: var(--my-color);
}

.el2 {
    color: var(--my-color);
}

.el3 {
    color: var(--my-color, #fa923f);
}
```

## Vendor Prefix
`flex` should be last so old legacy prefix won't overwrite the new one. If a browser understands the new one then it will use the new one. If they understand the legacy one then they will use it. If they don't understand the legacy and new one, it won't work. First is for old Safari, second is for Internet Explorer and third is for new Safari. Using prefix is recommended in display.
```css
    display: -webkit-box;
    display: -ms-flexbox;
    display: -webkit-flex;
    display: flex;
```

`http://shouldiprefix.com/` is a website to see what properties to prefix and what not to. There are also auto prefix tools to modify code to add prefixes. w3 is another website to see CSS modules.

## Support Queries
Support queries help to only apply if browser can use them. If browser can't support property inside () near the name `supports` in `@supports(display: grid)`, then they won't apply what is inside.
```css
@supports(display: grid) {
    .container {
        display: grid
    }
}

Font family is not related to grid so remove it.
```css
@supports(display: grid) {
    body {
        font-family: "Montserrat", sans-serif;
        margin: 0;
        display: grid;
        grid-template-rows: 3.5rem auto fit-content(8rem);
        grid-template-areas: "header"
            "main"
            "footer";
        /* padding-top: 3.5rem; */
        height: 100%;
    }
}
```

Code in `body` comes first.
```css
body {
    font-family: "Montserrat", sans-serif;
    margin: 0;
    padding-top: 3.5rem;
}

@supports(display: grid) {
    body {
        display: grid;
        grid-template-rows: 3.5rem auto fit-content(8rem);
        grid-template-areas: "header"
            "main"
            "footer";
        padding-top: 0;
        height: 100%;
    }
}
```

`and` can be replaced with `or`, `not` and `and not` for complex queries. A simple query is usually used though.
```css
@supports(display: grid) and {
    body {
        display: grid;
        grid-template-rows: 3.5rem auto fit-content(8rem);
        grid-template-areas: "header"
            "main"
            "footer";
        padding-top: 0;
        height: 100%;
    }
}
```

## Polyfills
Imports a JavaScript package to implement CSS features like in modern browsers but for browsers that don't support the CSS feature where you don't want to use `supports` to have a fallback or if there are no prefix that can be used. Not all CSS features have polyfills. Rem have polyfill but polyfills can be large and it can impact performance because it is a JavaScript package that will also be downloaded by the user to work.

## Reset Default
Reset defaults because browsers implement different defaults so do it manually or use a CSS package like normalize CSS that will reset some defaults but it can impact performance so just reset some defaults manually.

## Block Element Modifier
Using BEM can make naming easier. The order of parts in the name is .BLOCK__ELEMENT--MODIFIER (ex. `.main-menu__item--size-big` or `.button--success`).

## SASS
Install SASS. It can be installed with `ruby-sass`. A different approach can be done for a specific OS in `https://sass-lang.com/install`.

## SCSS Variable
Variable name need to start with `$` and then any value like `center` can be stored. When using variable name, include `$` in name.
`$main-color: 1rem;`

`$main-color: #521751;`

## List
List is a group of values which can be separated by whitespaces or commas.
```css
$main-color: #521751;
$border-default: 0.05rem solid $main-color;
```

Values separated by comma.
`$main-font-value: Arial, sans-serif;`

## Map
A collection of key value pairs. There is a name and then a value. Map is created with `()`.

Create a map and then use map-get() to get the value inside a map. First argument of `map-get` is name of map and then the name of the key to get the value.
```scss
$colors: (main: #521751, secondary: #fa923f);
$border-default: 0.05rem solid map-get($colors, main);
```

## Functions
`lighten` is a function in SASS. First argument is color and the second argument is percent value to how much it should be lightened. Use the function to assign to color as values. Then it is easy even if main color is changed since every other color will change.
`background: lighten(map-get($colors, main), 72%);`

## Import
In SASS, importing a `.css` will leave it as is (still `.css`) in the compiled vanilla CSS output. We can generate one big CSS file if we want and split it when developing it. It will mean an easier time managing it but still output one big file. We can use variables defined in the other file. We use a partial.

SASS import.
`@import "typography.css";`

Compiled output.
`@import "typography.css";`

or

`@import url(typography.css);`

## Partial
It is a file that starts with `_` and next is any name like `_variables.scss`.

Import the file with variables definitions code into the `main.scss`.

Put the import code in `main.scss`.
```scss
@import "_variables.scss";
@import "typography.css";
```

Use import in `typography.css` but change the file's name to `typography.scss` so the editor can use the proper highlighting.
```scss
@import "_variables.scss";

.char-highlight {
  font-weight: bold;
  font-size: 1.4rem;
  color: map-get($colors, main);
}
```

Change the code in `main.scss` to make the import use `.scss`.
`@import "typography.scss";`

The import in the compiled output `main.css` should not have an `import` but it should just copy the CSS code into `main.css` for one big file combined.

Use newer version which is `@use`. First file is named `_variables.scss` and contains variables definitions while the second file is named `typography.scss` and it is the second CSS file while the main CSS file is `main.scss`. They will be combined into one CSS file.
```scss
@use 'variables' as v;
@use 'typography';
```

Use `as` in `@use` then add `v.` when using variables.
`v.$size-default`

## Media Queries
In SASS, they can be nested.
```css
html {
  font-size: 94.75%;
  
  @media (min-width: 40rem) {
    font-size: 125%;
  }
}
```

## Inheritance
Use `@extend` directive followed by class name we want to inherit from to use inheritance.
`@extend .sass-section;`

## Mixins
Use `@mixin` directive followed by any name you want. Arguments can be used.

No arguments.
```scss
@mixin display-flex() {
  display: -webkit-box;
  display: -ms-flexbox;
  display: -webkit-flex;
  display: flex;
}
```

Use mixin with `@include` directive to subsitute the code.
```scss
.container {
  @include display-flex();
  flex: {
    direction: column;
    wrap: nowrap;
  }
  align-items: center;
  padding: v.$size-default * 3 0;
  box-sizing: border-box;
}
```

With argument.
```scss
@mixin media-min-width($width) {
  @media(min-width: $width) {
    font-size: 125%;
  }
}
```

Using mixin with dynamic content. Use `@content` directive. `font-size: 125%;` content will be injected into the mixin. Content hook is used.
```scss
@mixin media-min-width($width) {
  @media(min-width: $width) {
    @content;
  }
}

html {
  font-size: 94.75%;
  @include media-min-width(40rem) {
    font-size: 125%;
  }
}
```

## Ampersand Operator

```scss
.documentation-links {
  list-style: none;
  margin: v.$size-default 0 0 0;
  padding: 0;
  @include display-flex();
  flex-direction: column;

  li {
    margin: v.$size-tiny 0;
    background: white;
  }

  .documentation-link {
    text-decoration: none;
    color: map-get(v.$colors, main);
    display: block;
    padding: v.$size-tiny;
    border: v.$border-default;
  }

  .documentation-link:hover,
  .documentation-link:active {
    color: white;
    background: map-get(v.$colors, secondary);
    border-color: map-get(v.$colors, secondary);
  }
}
```

`:hover` and `:active` can't be nested under `.documentation-link`.

Can't be done. Hovering won't have an effect. It will be nested but there will be a space and then `:hover` will be placed instead of joined with the class name.
```scss
.documentation-links {
  list-style: none;
  margin: v.$size-default 0 0 0;
  padding: 0;
  @include display-flex();
  flex-direction: column;

  li {
    margin: v.$size-tiny 0;
    background: white;
  }

  .documentation-link {
    text-decoration: none;
    color: map-get(v.$colors, main);
    display: block;
    padding: v.$size-tiny;
    border: v.$border-default;

    :hover,
    :active {
        color: white;
        background: map-get(v.$colors, secondary);
        border-color: map-get(v.$colors, secondary);
    }
  }
}
```

Use `&` to tell the compiler we want `:hover` to be joined with class name. Works also not in just `:hover` but in normal class name like `&.class-name` or `&.active`.
```scss
.documentation-link {
    text-decoration: none;
    color: map-get(v.$colors, main);
    display: block;
    padding: v.$size-tiny;
    border: v.$border-default;

    &:hover,
    &:active {
      color: white;
      background: map-get(v.$colors, secondary);
      border-color: map-get(v.$colors, secondary);
    }
  }
```

## SASS and Command Line
When Webpack is used, a SASS loader can be implemented so command line won't be used as much. It will do SASS compilation as part of regular build workflow. You can implement tools that integrate with Webpack.