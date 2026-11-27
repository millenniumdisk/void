1995
brendan eich creates javascript (first ver.) in 10 days (named mocha)

1996
mocha changed name to livescript then to javascript to attract java developers for marketing (javascript has nothing to do with java)

microsoft launches ie, copying javascript from netscape and calling it jscript

1997
independent standard organization called ecma
ecma releases ecmascript 1 or es1, the first official standard for javascript (ecmascript is the standard, javascript the language in practice)

2009
es5 or ecmascript 5 is released

june 2015
es6 / es2015 (ecmascript 2015) was released - the biggest update
in 2015, ecmascript changed to an annual release cycle

2016 release of es2016 / es2017 / es2018 / es2019 / es2020 / es2021 / ...

one particularity about javascript release is backwards compatibility all the way to es1

code in 1997 placed in modern browser will still run in 2020

fundamental principle in javascript language and its development of don't break the web
this means that there is almost never anything removed from the language, but only added in new versions

- old features are never removed
- not really new versions, just incremental updates (releases)
- websites keep working forever

forwards compatibility
// totally made up code from 2089 and try to run in today's modern browser -> it will not work

c int add n <=> int 5 + n

javascript is not forwards compatible

how can we use modern javascript today?
because users might be using old version of browsers and there's no forwards compatibility

we need to consider two distinct scenarios
development and production
development phase is when you're building the site or application on your computer
to ensure you can use the latest javascript features in this phase, all you have to do is to use the most up to date version of google chrome browser or firefox
this will ensure that all the features will work

production is when your web application is finished, you deploy it on the internet and it is then running in your users' browsers
this is where problems might appear
because this is the part that we can't control
we can't control which browser the user uses
and we also can't assume that all our users always use the latest browsers
the solution to this problem is to convert these modern javascript versions back to es5 using a process called transpiling and also polyfilling
we will use a tool called babel to transpile our code
use babel to transpile and polyfill your code to convert it back to es5 to ensure browser compatibility for all users
only use babel after the app is developed when you want to ship or deploy the site or app to users

es5 - fully supported in all browsers (down to internet explorer 9)

es6 (es2015) to es2020 - (es6+ / modern javascript) well supported in all modern browsers (no support in old browsers) [most features can be used in production with transpiling and polyfilling]

es2021 to ... - (esnext) future versions (some features can be used in production with transpiling and polyfilling)