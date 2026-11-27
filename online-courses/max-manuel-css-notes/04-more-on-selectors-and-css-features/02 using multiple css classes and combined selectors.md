class selectors are useful

we can define reuseable rules with them and we can apply to any element we want to receive the rule

you can use two or more classes on one element

element with two classes or more

order of classes in html file is not important in class attribute
```html
<div class="class1 class2">

<a href="#" class="active">
```

each class will apply independently

if both classes define a style for the same property, specifity and order rules apply
```css
.class1 {
	
}

.class2 {

}
```

combined selector

tag selector with class selector

select the anchor tag with the active class

can target more than one element

you can have two classes combined or id in a class or tag with two classes

we can chain selectors into one selector to be more specific on what to select

the difference from a combinator is we are not selecting an element with active class that is nested in anchor like in `a .active` instead of `a.active`

`a#some-id` also works
get all anchor tags with the id

```css
a.active {

}
```

target elements with active class with anchor as direct or indirect parent
```css
a .active {

}
```

example code got shorthands and margin bottom is not shorthand because only margin bottom is changed

`<a href="#outro">Outro</a>` is a way to make a bookmark where the element section is going to be the place where the browser will scroll down to when the link with `#outro` it is clicked
```html
<section id="outro" class="main-section">
    <p>This is the outro section.</p>
</section>
```

add highlighted class to the element to make it have two classes

the two classes work independently

we could reuse classes anywhere in the document

separated by a whitespace

if both classes define a style for the same property

both classes apply style to the element

order of classes in html is not important but order of classes is important in css file

`a .active` is to select an element with an .active class and an anchor as direct or indirect parent

`a.active` is not an official combinator but it is useful to target elements more precisely

it is a combinator but also not a combinator

specificity and order rules apply
```html
<section id="intro" class="main-section highlighted">
    <p>This is the intro section.</p>
</section>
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
    <nav>
        <a href="#intro" class="active">Intro</a>
        <a href="#outro">Outro</a>
    </nav>
    <section id="intro" class="main-section highlighted">
        <p>This is the intro section.</p>
    </section>
    <section id="outro" class="main-section">
        <p>This is the outro section.</p>
    </section>
</body>

</html>
```

```css
body {
    font-family: sans-serif;
}

nav {
    margin-bottom: 16px;
    background: #fa923f;
    padding: 8px 0;
}

a {
    text-decoration: none;
    color: white;
    margin: 10px;
}

a.active {
	color: #521751;
}

.main-section {
    height: 800px;
    border: 1px solid #ccc;
    padding: 16px;
}

.highlighted {
	border: 2px solid #fa923f;
}
```