Want to use javascript? simple!

Go into the advanced options tab, enabled javascript and change the compiler type to "js" and make sure your hudder file is valid javascript!

Sections? Functions!
each section has it's own function which must return a string!
Example:
```js
function topleft() {
  return "this will appear in the top left section!";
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

use the builtin getVal(string) and setVal(string, object) function to get and set variables. (setVal should only be used to interact with other compilers or files)

Example:
```js
function topleft() {
  let fps = getVal("fps");
  setVal("fpsbutdifferent", fps+2);
  return "thy fps+2 is " + getVal("fpsbutdifferent");
}
```

more documentation will come out tomorrow~ish since it's 00:30am rn and I got school.