use classes almost always instead of ids

important annotation or !important is added after the value but before semi colon

!important overwrites or overrides specifity and all other selectors so the specific declaration would always be applied
```css
div {
	color: red !important;
}
```

you shouldn't really use !important

use specifity and rules to style your website according to your needs (and to write better css code in the end)

in most cases, it is not a good idea to use it because you're overwriting something that's baked into css

it quickly leads to bad code

you'll find yourself using !important all over the place and you're messing up your css code

there are some edge cases where it is fine to use it

don't use !important in general

code becomes hard to understand if we have !important

only border will be overwritten

height and padding will act normal

!important won't apply to height or padding

if you want to make orange border be applied again, you need to add !important to it too and you will end up with a complex code

edge cases are when there is js driven logic where you temporarily need to change your style or if you're using some third party styling package which is written in a bad way and uses some style tha you need to override

but normally you shouldn't use !important
```css
.main-section {
    height: 800px;
    border: 1px solid #ccc !important;
    padding: 16px;
}

.highlighted {
	border: 2px solid #fa923f;
	height: 200px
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