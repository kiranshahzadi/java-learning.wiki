
## Assignment#


## What Is a Class?

In the real world, you’ll often find many individual objects all of the same kind. There may be thousands of other bicycles in existence, all of the same make and model. Each bicycle was built from the same set of blueprints and therefore contains the same components. In object-oriented terms, we say that your bicycle is an instance of the class of objects known as bicycles. A class is the blueprint from which individual objects are created.

The following Bicycle class is one possible implementation of a bicycle:

class Bicycle {

int cadence = 0; int speed = 0; int gear = 1; }

## What is Object:-

An entity that has state and behavior is known as an object e.g. chair, bike, marker, pen, table, car etc. It can be physical or logical (tengible and intengible). The example of integible object is banking system.

An object has three characteristics:

state: represents data (value) of an object.
Behavior: represents the behavior (functionality) of an object such as deposit, withdraw etc.
Identity: Object identity is typically implemented via a unique ID.


{ Student1 s1=new Student1();//creating an object of Student

 System.out.println(s1.id); System.out.println(s1.name); } 

## Difference between object and class

There are many differences between object and class. A list of differences between object and class are given below:

## Object:

1) Object is an instance of a class. 2) Object is a real world entity such as pen, laptop, mobile, bed, keyboard, mouse, chair etc. 3) Object is a physical entity. 4) Object is created through new keyword mainly e.g. Student s1=new Student(); 5) Object is created many times as per requirement. 6) Object allocates memory when it is created. 7) There are many ways to create object in java such as new keyword, newInstance() method, clone() method, factory method and deserialization.

## Class:

1) Class is a blueprint or template from which objects are created. 2) Class is a group of similar objects. 3) Class is a logical entity. 4) Class is declared using class keyword e.g. class Student{} 5) Class is declared once. 6) Class doesn’t allocated memory when it is created. 7) There is only one way to define class in java using class keyword.

## PRIMITIVE DATATYPES:-

The primitive data types are the basic data types that are available in most of the programming languages. The primitive data types are used to represent single values. There are eight primitive data types supported by Java. Primitive data types are predefined by the language and named by a keyword.

Byte: Byte data type is an 8-bit signed two’s complement integer.

Default value is 0

short: Short data type is a 16-bit signed two’s complement integer.

Default value is 0.

int: Int data type is a 32-bit signed two’s complement integer.

The default value is 0.

long: Long data type is a 64-bit signed two’s complement integer.

Default value is 0L.

float: Float data type is a single-precision 32-bit IEEE 754 floating point.

Default value is 0.0f.

double: double data type is a double-precision 64-bit IEEE 754 floating point.

Default value is 0.0d.

boolean: boolean data type represents one bit of information.

There are only two possible values: true and false.

Default value is false.

char: char data type is a single 16-bit Unicode character.


## NON-PRIMITIVE DATATYPES:-

The data types that are derived from primary data types are known as non-Primitive data types. These datatypes are used to store group of values.

The non-primitive data types are:
Arrays

Structure

Union

linked list

Stacks

Queue etc
