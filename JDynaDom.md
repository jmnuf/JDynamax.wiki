# JDynaDom
This is the base class that, in theory, adapts to any or most DOM Elements.
## Methods:
### html
* First argument passed is the inner HTML to set give to the element
* Optional second argument is a boolean value that defines if the given text is appended onto the html or not, by default this is false
* if no arguments are given returns the inside HTML of an element
### outerhtml
* returns the outerhtml which is the tags and the inner html
### child
* Add the passed DOM Element or JDynaDom to the children of the current element or returns an array of the children of the element if no argument is given
### parent
* Set the element's parent by passing it as an argument (DOM Elements and JDynaDom instances are supported) or returns a reference towards the element's parent
### moveBefore
* Move the element right before the passed element 
### search
* Pass a string to search for a certain element inside the current element
### show
* Display the element if it was hidden
### hide
* Hide the element if it is visible
### eliminate
* Destroy the current element, removing it from the page
### css
* 
### id
* Set the element's id
### class
* Toggle a class or classes of the element
### hasClass
* Checks if the element has a class (No spaces supported, so only one class at the time can be checked)
### getListeners
* Returns the event listeners of the element
### addListener
* Takes 2 arguments, first one being the event and the second one is the function that should be executed when that event is triggerred
### removeListener
* Takes 2 arguments, first one being the event and the second one is the function that should no longer be executed when the event is triggerred