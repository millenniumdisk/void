six properties

color

font-size
font-family
font-style

text-transform
text-align
line-height


all h1 elements will be selected
```css
h1 {
	color: blue;
}
```

font-size is to specify the size of text
each property can take different types of values like length or keywords
blue is a keyword for color property
we can specify length in different units in css
```css
h1 {
	color: blue;
	font-size: 26px;
}
```

font-family - specify differnt fonts
the font should also be installed in the user's computer to see the output but there is a solution to that
we will not specify a real font family, we want the browser to use any font size that is a sans serif
```css
h1 {
	color: blue;
	font-size: 26px;
	font-family: sans-serif;
}
```

the serifs are the pointy ends of letters so sans serifs don't have pointy ends in letters

text-transform - we can turn text uppercase or other modifications
```css
h1 {
	color: blue;
	font-size: 26px;
	font-family: sans-serif;
	text-transform: uppercase;
}
```

font-style - can set text to italic and other modifications
```css
h1 {
	font-size: 26px;
	font-family: sans-serif;
	text-transform: uppercase;
	font-style: italic;
}
```

just because h1 is the main heading doesn't mean it needs to be the biggest size text
```css
h1 {
	font-size: 26px;
	font-family: sans-serif;
	text-transform: uppercase;
	font-style: italic;
}

h2 {
	font-size: 40px;
	font-family: sans-serif;
}

p {
	font-size: 22px;
	font-family: sans-serif;
}
```

line-height - the spacing between lines in a paragraph and default value is 1

```css
h1 {
	font-size: 26px;
	font-family: sans-serif;
	text-transform: uppercase;
	font-style: italic;
}

h2 {
	font-size: 40px;
	font-family: sans-serif;
}

p {
	font-size: 22px;
	font-family: sans-serif;
	line-height: 1.5;
}
```

the <a>, <em> and <strong> elements inside <p> also got modified because of inheritance even if there's no css rule for those elements

text-align - we can center text with text-align. the element will be centered of its parent element
```css
h1 {
	font-size: 26px;
	font-family: sans-serif;
	text-transform: uppercase;
	font-style: italic;
}

h2 {
	font-size: 40px;
	font-family: sans-serif;
}

h3 {
	font-size: 30px;
	font-family: sans-serif;
}

h4 {
	font-size: 20px;
	font-family: sans-serif;
	text-transform: uppercase;
	text-align: center;
}

p {
	font-size: 22px;
	font-family: sans-serif;
	line-height: 1.5;
}
```

we don't style the <ul> and <ol> that are the parent elements of the <li>
we style the <li>
font size is 16 pixels by default
```css
h1 {
	font-size: 26px;
	font-family: sans-serif;
	text-transform: uppercase;
	font-style: italic;
}

h2 {
	font-size: 40px;
	font-family: sans-serif;
}

h3 {
	font-size: 30px;
	font-family: sans-serif;
}

h4 {
	font-size: 20px;
	font-family: sans-serif;
	text-transform: uppercase;
	text-align: center;
}

p {
	font-size: 22px;
	font-family: sans-serif;
	line-height: 1.5;
}

li {
	font-size: 20px;
	font-family: sans-serif;
}
```