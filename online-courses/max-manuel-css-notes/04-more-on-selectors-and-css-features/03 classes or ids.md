classes

classes are reusable

classes can be used to mark and name things for styling purposes only

using classes is a first pick than using tag selectors because tag selectors or other selectors have less control (you use h1 selector and accidentally styles other h1 in the same page instead of just 1 h1)

tag selectors is for generic styles that affect all elements

id

id selectors are also decent

used only once

ids have a non css meaning

ids means we can link

on-page link

an element with an id can be linked so clicking an anchor tag can make the browser scroll down to the element with the id that is connected like a bookmark

the bookmark is baked in html and it is not related to css at all

using classes can also be used with javascript to only modify css

don't add id if you only want to style an element

using ids just to apply style is not recommended

use classes even if it will only be used one time only

id introduces other effects (not bad or horrible but not optimal)

use id if it will semantically make sense

ids are not only for styling purposes

clicking the anchor or link moves to the specific element with that id because the url of anchor is that id
```html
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