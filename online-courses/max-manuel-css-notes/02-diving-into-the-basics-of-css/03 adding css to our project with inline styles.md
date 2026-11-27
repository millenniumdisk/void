inline css
there are 3 ways to add css to an html file and inline css is one of those

we can add css to an html file by using inline css

use the style attribute in any html element to add inline css

`background: #ff1b68;` is a declaration because it got a property and value (css declaration is one line of property and value)

background property styles the background of the element
```html
<section style="background: #ff1b68;">
	<h1>Get the freedom you deserve.</h1>
</section>
```

use ; when we have multiple css rules
```html
<section style="background: red; color: green;">
  <h1>Get the freedom you deserve.</h1>
</section>
```

inline css is not recommended to use since inline css is hard to read if project is big

we will use selectors next to add css

color can be a background
image can be a background also
color value can be hex value
the what to style is the property
how it should be styled is the value
red as value is predefined color value

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>uHost</title>
    <link rel="shortcut icon" href="favicon.png">
</head>

<body>
    <main>
        <section style="background: #ff1b68;">
            <h1>Get the freedom you deserve.</h1>
        </section>
    </main>
</body>

</html>
```