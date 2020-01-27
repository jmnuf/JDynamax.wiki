## JDynaDom
This is the base class that, in theory, adapts to any DOM Element.
The instance methods it has are:
* **html**
* * First argument passed is the inner HTML to set give to the element
* * Optional second argument is a boolean value that defines if the given text is appended onto the html or not, by default this is false
* * if no arguments are given returns the inside HTML of an element
* **outerhtml**
* * returns the outerhtml which is the tags and the inner html
* **child**
* **parent**
* **moveBefore**
* **search**
* **show**
* **hide**
* **eliminate**
* **css**
* **id**
* **class**
* **hasClass**
* **getListeners**
* **addListener**
* **removeListener**