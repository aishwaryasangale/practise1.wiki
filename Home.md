1)what is difference between Interfaces and Abstract Class.
Interface-  1)Interface supports multiple inheritance.
            2)Interface has only static and final variables.
	    3)interface keyword used for declaration.
            4)It does not have members like private or protected it is public by default.
            5)we can implement interface with the help of keyword "implements"

Abstract class- 1)Abstract class doesn't support multiple inheritance.
		2)Abstract class can have final, non-final, static and non-static variables.
                3)abstract keyword used for declaration.
                4)Abstract class can have members like private,protected.
                5)we can implement interface with the help of keyword "extends"	

2) What is method overriding ?
If child class has the same method as declared in the parent class, then it is called as method overriding in Java. 

3) What is method overloading ?
If a class has multiple methods having same name but different in parameters, it is known as Method Overloading.

5)What is basic difference between method and constructor ?
Constructor - A constructor must have same name as that of the class.A constructor can not have any return type
Method - A method name can not be same as class name.A method can have a return type.

6)What is CAllbyRef and CallbyValue ?
When we passing the values of variables while calling the function then it is called as call by value.
When we passing the address of variable while calling the fuction then it is called as call by referance.

7)How string manages its memory ?
In case of string heap is used for storage purpose. 
In that heap memory JVM allocates some memory specially meant for string literals this part of the heap memory is called String Constant Pool.
Whenever we create a string object using string literal, that object is stored in the string constant pool.e.g String s1 = "ram"; 
then it will be stored in the String Constant Pool. 
whenever we create a string object using new keyword, such object is stored in the heap memory.e.g. String s2 = new String("ram");
then it will be stored in the heap memory.

