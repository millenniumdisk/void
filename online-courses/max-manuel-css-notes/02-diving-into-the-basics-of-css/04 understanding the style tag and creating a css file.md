the other way out of 3 ways to include css in an html page is internal css

we can use <style> or the style tag inside the bottom most part of head to add css in an html file
```html
<head>
		<style>
			/* css code here */
		</style>
</head>
```

css rule

select all section in the html page
```css
section {
	background: #ff1b68;
}
```

internal css

there is no need to add style attribute to each html element when using internal css unlike in inline css

select all section
```html
<head>
		<style>
			section {
				background: #ff1b68;
			}
		</style>
</head>
```

a css rule contains the same property with value but needs a selector to know the element to select

selector tells css which element to assign the declaration

selector needs tag name and curly braces

multiple selectors can be added to multiple elements

look for all section elements
```html
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>uHost</title>
    <link rel="shortcut icon" href="favicon.png">
		<style>
			section {
				background: #ff1b68;
			}
		</style>
</head>
```

external stylesheet
or external css

external css is one of the 3 ways to add css in an html page

external css is the recommended way of adding css to an html page for following separation of concerns between html and css and we won't bloat head in html file when css becomes big then browser can cache the stylesheet and doesn't need to redownload the css file when it is used in many html pages unlike when internal css code is used which makes the file size of the html file bigger which will mean slower download of the page

we need to create a css file with .css file extension

css file will contain css code

write css rules in the css file

include the css file in html file to add css
use link element and then use stylesheet as value to rel to say we are adding a stylesheet and put a value to hyper reference attribute that points to the css file

css file is in the same folder as html file so the name is only needed as value in hyper reference attribute with file extension
```html
<head>
	<link rel="stylesheet" href="main.css">
</head>
```

if css file is in a folder
subfolder/filename.css

css-files is a folder and css file is inside that folder
```html
<head>
	<link rel="stylesheet" href="css-files/main.css">
</head>
```

link css file to html

set rel to stylesheet to inform it we're including a stylesheet

hyper reference is main.css since css file is in the same folder
```html
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>uHost</title>
    <link rel="shortcut icon" href="favicon.png">
		<link rel="stylesheet" href="main.css">
</head>
```

external css is recommended because it will not bloat head in html file when css code becomes big

and if the same stylesheet is used in multiple pages, the browser can cache the stylesheet and doesn't need to redownload it for every new page

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>uHost</title>
    <link rel="shortcut icon" href="favicon.png">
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
```