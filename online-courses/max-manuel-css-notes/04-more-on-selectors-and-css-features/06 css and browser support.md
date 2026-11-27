browser support is important

when using a certain feature in css like a certain type of selector or a certain property or certain style, check if the browsers of your target audience supports that feature, otherwise you can't use it

there is a way on how you can implement certain features which might not be supported in all browsers in a way that they still work in most browsers

checking browser support is important

sometimes you can't use a certain feature because the browser you need to support doesn't know the feature

in mdn, at the end of every page there is a browser support section in a css property or css selector

basic support and then extended versions of that feature

version specification works on that feature and you can see what's recommended (what most browsers typicall already implement) and what might be coming in the future

it ensures that you are not building your page with something which most of your users can't use

not everyone is using chrome or firefox

can i use .com

search for a certain feature like background

also includes javascript features

you can also see how much of the market is reached when using that feature

strong

partial support

you can decide if partial support if enough for you if some crucial feature is missing and only the strong support counts for you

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