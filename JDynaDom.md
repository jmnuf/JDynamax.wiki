# JDynaDom
This is the base class that, in theory, adapts to any or most DOM Elements.
## Methods:
* **html**
  * First argument passed is the inner HTML to set give to the element
  * Optional second argument is a boolean value that defines if the given text is appended onto the html or not, by default this is false
  * if no arguments are given returns the inside HTML of an element
* **outerhtml**
  * returns the outerhtml which is the tags and the inner html
* **child**
  * Add the passed DOM Element or JDynaDom to the children of the current element or returns an array of the children of the element if no argument is given
* **parent**
  * Set the element's parent by passing it as an argument (DOM Elements and JDynaDom instances are supported) or returns a reference towards the element's parent
* **moveBefore**
* **search**
* **show**
* **hide**
* **eliminate**
* **css**
* **id**
* **class**
  * Toggle a class or classes of the element
* **hasClass**
  * Checks if the element has a class (No spaces supported, so only one class at the time can be checked)
* **getListeners**
* **addListener**
* **removeListener**