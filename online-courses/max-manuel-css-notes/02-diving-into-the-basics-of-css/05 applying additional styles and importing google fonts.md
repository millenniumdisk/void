# font color and font-family

we will style the sections differently

## color property
color property changes the color of the text

select all h1 and change the coior of text
```css
h1 {
	color: white;
}
```

## font-family property
font-family property is the way the font looks like

font family can have serif, sans serif and monospace as value
not assigning a font family will make the browser use the standard font
in the browser settings, different fonts will be each assined to serif, sans serif and monospace

we have choices for the font family
we can use a default font family like sans-serif
sans-serif will use the default setup in your browser
in browser preferences or settings
the standard font is the default font
sans serif, serif and monospace are great values because they will use the browser default fonts that are displayed on the browser preferences or settings
you can rely on these keywords picking fonts that looks at least to some extent in the way you want because you can ensure it's a sans serif or serif font as you fallback to the browser default for that kind of font
we are not limited to fonts included in the system though

## externally imported font
use an externally imported font
we're dynamically importing with a link from google fonts
we can rely that the font will be loaded on any machine
use google fonts to use a font that is not installed in the user's machine
https://fonts.google.com/
https://fonts.google.com/?query=anton
you can include fonts in any web page
use anton font
click plus button to add the font or get font button

get the import link
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Anton&display=swap" rel="stylesheet">
```

add it to html head
it is added to bottom most part but above link tag for css file

and the css code (new from google fonts)
```css
.anton-regular {
  font-family: "Anton", sans-serif;
  font-weight: 400;
  font-style: normal;
}
```

or

old css code from google fonts
```css
h1 {
	color: white;
	font-family: "Anton", sans-serif;
}
```

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>uHost</title>
    <link rel="shortcut icon" href="favicon.png">
		
		<link rel="preconnect" href="https://fonts.googleapis.com">
		<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
		<link href="https://fonts.googleapis.com/css2?family=Anton&display=swap" rel="stylesheet">

		<link rel="stylesheet" href="main.css">
</head>

<body>
    <main>
        <section>
            <h1>Get the freedom you deserve.</h1>
        </section>
				<section>
					<h1>Choose Your Plan</h1>
				</section>
    </main>
</body>

</html>
```

```css
section {
	background: #ff1b68;
}

h1 {
	color: white;
	font-family: "Anton", sans-serif;
}
```