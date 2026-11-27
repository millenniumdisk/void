Inline Script
Inline script can be used without creating a new `.js` file. Download starter code. Put code inside as the last line inside head element of HTML file. It is good practice to end a line of code with a semicolon or `;`.
```html
<script>
    let js = "amazing";

    if (js === "amazing") alert("JavaScript is FUN!");
</script>
```

Show an Output
Use `console.log()`. We can see in dev tools console the line number from where the output is from.
```jsx
<script>
    let js = "amazing";

    if (js === "amazing") alert("JavaScript is FUN!");

    console.log(40 + 8 + 23 - 10);
</script>
```

Separation of Concerns
Create a new file with the name `script.js`. Standard name for a JS script. Remove code inside `script` in HTML.


Inside body element in HTML file, put a `script` as the most bottom part of body element. Specify `src` attribute. Put the location of the `.js` file. `script.js` is in the same folder as `index.html` file so just write the filename. No need to use entire path of the file.
`<script src="script.js"></script>`
