Lab 8 - Polymorphism

1.
The reference type is Product, while the object type is Book. The reference type controls which methods we can access.

2.
It fails because Product does not have a getAuthor() method. Only Book has this method.

3.
Because of polymorphism. Each product can have its own price calculation.

4.
It tells Java that we are overriding a parent method. It also helps detect coding mistakes.

5.
Because Electronics extends Product, so ProductService can handle it without any changes.


Lab 9 - Interface

1. 
Extends inherits from a class, while implements uses an interface.

2.
Because they are different types of objects. Both can implement Printable.

3.
Because Printable does not have a calculatePrice() method.

4.
Java uses polymorphism to call the correct method for each object.

5.
Java showed a compilation error because the required method was missing.

6.
Because Customer implements Printable, so the existing service can display it.
 