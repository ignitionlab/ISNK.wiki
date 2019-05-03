## Declaring Variables:
**Var**
- Mutable variable
- Value set when assigned
- Value can later be changed

**val**
- Assigned once (read only) variable 
- Value set when assigned
- Vale cannot be changed once set

***
Define types using the _class_ keyword
Type name follows the _class_ keyword
Class body enclosed in brackets {}

What commonly makes up a class?
- Properties
- Primary Constructor
- Functions
- Initialisation Blocks
- Secondary Constructors

Properties:
- Are used to represent a value within a class
- Must specify mutability so either declare a var when mutable or declare a val when assign once
- Can simply store and return value
- Can optionally associate code

### Example -  Class with Properties
class Person {
val name: String = "Jim" var weightLBS: Double = 0.0 var weightKilos: Double } 

Functions:
To declare function we use the _fun_ keyword
