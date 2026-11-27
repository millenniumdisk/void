# 09-object-references-in-practice-shallow-vs-deep-copies

```js
// objects inside jessicaCopy are just references with this code
// so the original object can still be modified with this
// shallow copy (nested object isn't copied)
const jessicaCopy = {…jessica};
```

```js
// object inside jessicaClone won't modify the original object
// structuredClone() is used
// deep clones
const jessicaClone = structuredClone(jessica);
jessicaClone.family.push('Mary');
jessicaClone.family.push('John');
```