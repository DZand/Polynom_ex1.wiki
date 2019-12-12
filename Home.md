the project polynom_ex1 represent some kinds of class like: Monom, Polynom, ComplexFunction,Function_GUI and more.
threr is junit for all the class in the project.
in this wiki page you will find details for all the class in our project.
Monom class: 
The monom class represent monom from the form : 
ax^b -> a represent the coefficient of the monom (can be double) while b represent the power of the monom (must be integer). 
This class contain:
**3 builders:** 
1.builder that get integer for power and double for coefficient. 
2.builder that get monom and set the 
coefficient and the power of this monom. 
3. builder that get a string and check if the string is valid, if not he throw excexpation, then he split the string by x, remove the '*' if exist, change coefficient from string to double.
Remove the power from the string,  Check if the power is a negative number, change power from String to Integer. and then set the power and set the coefficient.
functions:
1. derivative - this function do derivative to our monom. if the power is zero she return zero monom else she multiplay the coefficient in the power and set the new coefficient and decrese in one the power and set the new power.
2. f - the function multiplay the coefficient in the power will the power in power with the value of x and return the answer.
3. isZero - check if the coefficient is zero if yes return true else return false.
4. add - the function check if the power of two monom is equal if yes set the coefficient to be the new coefficient + the this. coefficient else throw exception.
5. multipy - the function get monom and set the coefficient to be the coefficient of the new monom multiply the coefficient of the this monom. and set the power to be the new power + the this power. 
6. toString - the function build a string. she take the coefficient + "x^" + the power.
7. equals - the function get object and return true if the coefficient of the object less the coefficient is less then the EPSILON and check if the power is equals, else return false.
8. getNewZeroMonom - return the zero monom. 
9. isMonomStringValid - the function get string and if the string in empty/null OR the string contains invalid characters, she throw exception and 
10. initFromString - the function get string and and return function from type monom.
11. copy - the function copy the monom and return function from type monom.

**polynom class:**
polynom class represent polynom from the form: 
•	ax^b+ax^b-ax^b -> the polynom contains from monom object.
This class contain:
the veraeble: Comparator and list Of Monom.
the following builder: 
1. default builder - create new arrayList and add to him the zero monom.
2. builder from string - get a string and check if the string is valid, replace all the - by the +- ,split the string by '+', run on the new array and send him to builder of monom and ass to the arrayList. in the end we sort the arrayList.
the functions: 
2. f - function itertor on the arrayList and send each monom to the function f of the monom and do sum of all the value.
3.add polynom to polynom – run with itertor on the arraylist of the get polynom and add each monom to the this arraylist. in the end remove zero monoms and sort the array.
4. add monom to polynom - the function run on itertor on the array list and check if the adding monom is with the same power of one of the monom in the list if yes the adding monom merge to the monom in the arraylist else the monom add to the list of monom.
5. substract - function that get polynom and run with itertor on the list of monom each monom multiplay in -1 and then add him to the this list of monom. 
6. isZero - function that check if the polynom  is zero 
7. multiply - function multiply polymon in polynom 
8. equals - check if two polynom are equals 
9. removeSamePower – function check if there are 2 Monoms with the same power in this case she union between them. 
10. root – function that compute a value x between two given x. with two conditions.
11. copy – function that do a deep copy to new polynom  
12. area – This function compute Riemann's Integral over this Polynom starting from x0, till x1 using eps size steps. 
13. isPolynomStringValid – check if the polynom contains only valid character.  
14. removeZZeroMonoms – function that in case thrae is zero monon is remove it from the polynom

**ComplexFunction**
complex function class represent function from the type: 
•	Operation(function,function)
This class contain the following functions:
builder:
1. defauly builder: polynom-> ComplexFunction: None(function)
2. function,function,string-> ComplexFunction: valueOfString(function, function)
3. function, function, operation-> ComplexFunction: Operation(function, function)	
4. function-> ComplexFunction: Operation(function, function)
function: 
1. f(x) - function calculate the value of y in a given x
2. initFromString(String) - function that get Sring and build from him ComplexFunction
3. copy() - copy the ComplexFunction 
4. calculate function - plas(function), mul(function), div(function), max(function), min(function), comp(function
5. toSring() - return string of ComplexFunction
6. equals(Object) - check if Object equals to ComplexFunction.

**Function_GUI **
Function_gui class represent geaf of function.
function: 
•	function from collection of arrayList that impement to arrayList of function: size(), isEmpty(), contains, Iterator(), toArray(), add(function), remove(object), containsAll(), addAll(function), removeAll(), retainAll(), clear().
•	InitFromFile – initialize a new collection of functions from a file.
•	saveToFile – save file.
•	drawFunctions – draw functions from the arrayList of functions in a GUI window using the given parameters.
•	drawFunctions – Draws all the functiona in the collection in a GUI window using the given JSON file.
