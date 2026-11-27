play around with pseudo classes in mdn list of pseudo classes

invalid and focus pseduo classes will be encountered later

not pseudo class

:not()

not allows us to reverse a certain rule or exclude a certain selector

select any element that is not a p

some browsers support more complex selectors but most browsers don't

the ability to list more than one selector is experimental

select elements that are not paragraph elements
```css
:not(p) {
	color: blue;
}
```

select anchor tags that does not have active class
```css
a:not(.active) {
	color: blue;
}
```

don't add a whitespace

this will select any elements that are nested in anchor and that do not have active class
```css
a :not(.active) {
	color: blue;
}
```

:not can be useful in some situations but there is a positive way of writing a rule

we can have blue as default style for all links then a.active got more information so it got more specifity and we can change its color

positive way or positive cases is recommended because it is easy to mess up with not selector, you can write complicated and hard to understand rules

css code has to be parsed and applied from top to bottom

not is harder to check so performance is not good

positive cases is better performance

use not with caution but there can be situations where it allows you to achieve exactly what you want it to achieve

we can just use blue as color for all links and a:active will have higher specificity so no need to change order

use positive way because it is easy to mess up when using :not 

you can write overly complicated and hard to understand rule with :not so it is not good
```css
a.active {
	color: #521751;
}

a {
	color: blue;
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

a {
	color: blue;
}

.main-section {
    height: 800px;
    border: 1px solid #ccc;
    padding: 16px;
}

.highlighted {
	border: 2px solid #fa923f;
	height: 200px
}
```