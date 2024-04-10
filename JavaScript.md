Want to use javascript? simple!

Go into the advanced options tab, enabled javascript and change the compiler type to "js" and make sure your hudder file is valid javascript!

Sections? Functions!
each section has it's own function which must return a string!
Example:
```js
function topleft() {
  return "this will appear in the top left section!"
}
```
The functions will be executed in the following order:
```js
topleft()
bottomleft()
topright()
bottomright()
createElements()
```

more documentation will come out tommorowish since it's 00:30am rn and I got school.