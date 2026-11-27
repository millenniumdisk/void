there are three places where we can write css
inline css
internal css
external css

inline css - writing the css code inside the html element
inline styles should usually never be used
```html
<h1 style="color: blue">The Code Magazine</h1>
```

internal css
css rule can be added in the html file by adding <style> in head element
```html
<head>
	<meta charset="UTF-8" />
	<title>The Basic Language of the web: HTML</title>
	<style>
		h1 {
			color: blue;
		}
	</style>
</head>
```

external css
css file can have any name but use style.css
information about the page goes to <head> so we should tell the html page that we want to use a css file
link element is used to link the html file and css file
we give the path of where the css file is located in the href of link element
we tell the html ahead of time that it is a stylesheet
always use external css
```html
<head>
	<meta charset="UTF-8" />
	<title>The Basic Language of the web: HTML</title>

	<link href="style.css" rel="stylesheet" />

</head>
```