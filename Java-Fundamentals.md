### Content

* [Literals and Bitwise Operators](#literals_and_bitwise_operators)
* [Java Character and String Encoding] (#character_and_string_encoding)
* [Java Generic] (#generic)
* [Object.equals, ==, java.lang.Comparable, and java.util.Comparator] (#comparison)
* [Local Variable Needs to be Final or Effective Final in Anonymous Inner Class] (#final_local_variable)
* [Random Number] (#random)

### Literals and Bitwise Operators <a name="literals_and_bitwise_operators"/>
Character and string:

A character can have value between \u0000 t0 \uFFFF. However the range between \uD800 to \uDFFF is reserved for surrogate pair. Between \uD800 t0 \uDBFF is the range for high surrogate. Between \uDC00 to \uDFFF is for low surrogate.

String can contain surrogate pair which is within the range between \u10000 to \u10FFFF. It has to be specified by two characters but will be displayed as 1. For example, String, "\u0041\uD801\uDC37", contains two literals, three characters, and hence the string length is 3. UTF-8 encoded array size is 5 which is one byte for character 'A' and 4 bytes for the surrogate pair. UTF-16 encoded array size is 8 which include a 2 byte UTF-16 marker and the sum of 2 bytes of every characters. 

Integer literals:

    Decimal: Base 10, whose digits consists of the numbers 0 through 9; this is the number system you use every day
    Hexadecimal: Base 16, whose digits consist of the numbers 0 through 9 and the letters A through F
    Binary: Base 2, whose digits consists of the numbers 0 and 1 (you can create binary literals in Java SE 7 and later)

To convert a number to its opposite sign, add 1 to the bitwise compliment of the value. For example, ~5+1 will result in -5.

Bitwise operator works on bits and performs bit-by-bit operation. Assume if a = 60; and b = 13; now in binary format they will be as follows:

    a = 0011 1100
    b = 0000 1101

-----------------

    a&b = 0000 1100
    a|b = 0011 1101
    a^b = 0011 0001 (bitwise xor)
    ~a  = 1100 0011 (butwise compliment)

[Show example] (https://github.com/bwsoft/athena/blob/master/athena/src/main/java/com/bwsoft/athena/misc/BitOperator.java).

See also:
* [Java basic operators](http://www.tutorialspoint.com/java/java_basic_operators.htm)
* [Primitive data type and literals] (https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html)

### Java Character and String Encoding <a name="character_and_string_encoding"/>

The char data type is a single 16-bit Unicode character. It has a minimum value of '\u0000' (or 0) and a maximum value of '\uffff' (or 65,535 inclusive). When chars are "serialized" using UTF-8, they may produce one, two or three bytes in the resulting byte array.

Java strings are encoded in memory using UTF-16. Unicode codepoints that do not fit in a single 16-bit char will be encoded into two 16-bit code units called surrogate pairs. String.length() is equal to the number of 16-bit Unicode characters in the string. A surrogate pair, though representing a character in the real world, will be counted as two characters in java.

Platform default encoding will decide how the string will be represented by a byte array in case the default string.getBytes is invoked. Hence it is a good practice to specify the character encoding in getBytes() or new string(byte[], charset) to avoid the uncertainty introduced by the platform dependency.

[Show example](https://github.com/bwsoft/athena/blob/master/athena/src/main/java/com/bwsoft/athena/misc/CharEncoding.java).

See also
* [UTF-8 - Wikipedia](https://en.wikipedia.org/wiki/UTF-8)
* [UTF-16 - Wikipedia] (https://en.wikipedia.org/wiki/UTF-16)

### Java Generic <a name="generic"/>

**Bounded type parameters and multiple bounds**

    <T extends B1 & B2 & B3>

A type variable with multiple bounds is a subtype of all the types listed in the bound. If one of the bounds is a class, it must be specified first. For example:

    Class A { /* ... */ }
    interface B { /* ... */ }
    interface C { /* ... */ }

**Generic classes and subtyping**

Given two concrete types A and B (for example, Number and Integer), MyClass<A> has no relationship to MyClass<B>, regardless of whether or not A and B are related. The common parent of MyClass<A> and MyClass<B> is Object.

You can subtype a generic class or interface by extending or implementing it. The relationship between the type parameters of one class or interface and the type parameters of another are determined by the extends and implements clauses.

Using the Collections classes as an example, ArrayList<E> implements List<E>, and List<E> extends Collection<E>. So ArrayList<String> is a subtype of List<String>, which is a subtype of Collection<String>. So long as you do not vary the type argument, the subtyping relationship is preserved between the types.

**Type Inference and Generic Methods**

Generic Methods introduced you to type inference, which enables you to invoke a generic method as you would an ordinary method, without specifying a type between angle brackets. The inference algorithm tries to find the most specific type that works with all of the arguments

To illustrate this last point, in the following example, inference determines that the second argument being passed to the pick method is of type Serializable:

    static <T> T pick(T a1, T a2) { return a2; }
    Serializable s = pick("d", new ArrayList<String>());

**Target Types**

The Java compiler takes advantage of target typing to infer the type parameters of a generic method invocation. The target type of an expression is the data type that the Java compiler expects depending on where the expression appears. Consider the method Collections.emptyList, which is declared as follows:

    static <T> List<T> emptyList();

Consider the following assignment statement:

    List<String> listOne = Collections.emptyList();

This statement is expecting an instance of List<String>; this data type is the target type. Because the method emptyList returns a value of type List<T>, the compiler infers that the type argument T must be the value String. This works in both Java SE 7 and 8. Alternatively, you could use a type witness and specify the value of T as follows:

    List<String> listOne = Collections.<String>emptyList();

However, this is not necessary in this context. It was necessary in other contexts, though. Consider the following method:

    void processStringList(List<String> stringList) {
        // process stringList
    }

Suppose you want to invoke the method processStringList with an empty list. In Java SE 7, the following statement does not compile:

    processStringList(Collections.emptyList());

The Java SE 7 compiler generates an error message similar to the following:

    List<Object> cannot be converted to List<String>

The compiler requires a value for the type argument T so it starts with the value Object. Consequently, the invocation of Collections.emptyList returns a value of type List<Object>, which is incompatible with the method processStringList. Thus, in Java SE 7, you must specify the value of the value of the type argument as follows:

    processStringList(Collections.<String>emptyList());

This is no longer necessary in Java SE 8. The notion of what is a target type has been expanded to include method arguments, such as the argument to the method processStringList. In this case, processStringList requires an argument of type List<String>. The method Collections.emptyList returns a value of List<T>, so using the target type of List<String>, the compiler infers that the type argument T has a value of String. Thus, in Java SE 8, the following statement compiles:

    processStringList(Collections.emptyList());

**Type Inference and Instantiation of Generic Classes**

You can replace the type arguments required to invoke the constructor of a generic class with an empty set of type parameters (<>) as long as the compiler can infer the type arguments from the context. This pair of angle brackets is informally called the diamond.

**Type Inference and Generic Constructors of Generic and Non-Generic Classes**

Note that constructors can be generic (in other words, declare their own formal type parameters) in both generic and non-generic classes. Consider the following example:

    class MyClass<X> {
      <T> MyClass(T t) {
        // ...
      }
    }

Consider the following instantiation of the class MyClass:

    new MyClass<Integer>("")

This statement creates an instance of the parameterized type MyClass<Integer>; the statement explicitly specifies the type Integer for the formal type parameter, X, of the generic class MyClass<X>. Note that the constructor for this generic class contains a formal type parameter, T. The compiler infers the type String for the formal type parameter, T, of the constructor of this generic class (because the actual parameter of this constructor is a String object).

**Upper Bounded Wildcards**

An upper bounded wildcard restricts the unknown type to be a specific type or a subtype of that type. To declare an upper-bounded wildcard, use the wildcard character ('?'), followed by the extends keyword, followed by its upper bound. Note that, in this context, extends is used in a general sense to mean either "extends" (as in classes) or "implements" (as in interfaces).

**Unbounded Wildcards**

Consider the following method, printList:

    public static void printList(List<Object> list) {
        for (Object elem : list)
            System.out.println(elem + " ");
        System.out.println();
    }

The goal of printList is to print a list of any type, but it fails to achieve that goal — it prints only a list of Object instances; it cannot print List<Integer>, List<String>, List<Double>, and so on, because they are not subtypes of List<Object>. To write a generic printList method, use List<?> because for any concrete type A, List<A> is a subtype of List<?>.

**Lower Bounded Wildcards**

A lower bounded wildcard restricts the unknown type to be a specific type or a super type of that type.

The following code adds the numbers 1 through 10 to the end of a list:

    public static void addNumbers(List<? super Integer> list) {
        for (int i = 1; i <= 10; i++) {
            list.add(i);
        }
    }

The method works on List<Integer>, List<Number>, and List<Object> — anything that can hold Integer values.

**Wildcards and Subtyping**

    List<? extends Integer> intList = new ArrayList<>();
    List<? extends Number>  numList = intList;  // OK. List<? extends Integer> is a subtype of List<? extends Number>

Because Integer is a subtype of Number, and numList is a list of Number objects, a relationship now exists between intList (a list of Integer objects) and numList. 

**Guidelines for Wildcard Use**

Define an "In" Variable as a variable serves up data to the code. Imagine a copy method with two arguments: copy(src, dest). The src argument provides the data to be copied, so it is the "in" parameter.

Define an "Out" Variable as a variable holds data for use elsewhere. In the copy example, copy(src, dest), the dest argument accepts data, so it is the "out" parameter. 

Wildcard Guidelines: 

* An "in" variable is defined with an upper bounded wildcard, using the extends keyword.
* An "out" variable is defined with a lower bounded wildcard, using the super keyword.
* In the case where the "in" variable can be accessed using methods defined in the Object class, use an unbounded wildcard.
* In the case where the code needs to access the variable as both an "in" and an "out" variable, do not use a wildcard.

These guidelines do not apply to a method's return type. Using a wildcard as a return type should be avoided because it forces programmers using the code to deal with wildcards.

See [Demo] (https://github.com/bwsoft/athena/blob/master/athena/src/main/java/com/bwsoft/athena/misc/GenericDemo.java)

## Object.equals, ==, java.lang.Comparable, and java.util.Comparator <a name="comparison"/>

* equals will only compare what it is written to compare, no more, no less.
* if a class does not override the equals method, then it defaults to the equals(Object o) method of the closest parent class that has overridden this method.
* If no parent classes have provided an override, then it defaults to the method from the ultimate parent class, Object, and so you're left with the Object#equals(Object o) method. Per the Object API this is the same as ==; that is, it returns true if and only if both variables refer to the same object, if their references are one and the same. Thus you will be testing for object equality and not functional equality.
* Always remember to override hashCode if you override equals so as not to "break the contract". As per the API, the result returned from the hashCode() method for two objects must be the same if their equals methods shows that they are equivalent. The converse is not necessarily true.
* == returns true if the object reference on either side of the operator refers to the same object.
```
@Override
public boolean equals(Object obj) {
       final Product other = (Product) obj;
       if (id != other.id)
           return false;
       return true;
}

// can be generated from eclipse IDE directly
@Override
public boolean equals(Object obj) {
       if (this == obj)
           return true;
       if (obj == null)
           return false;
       if (getClass() != obj.getClass())
           return false;
       final Product other = (Product) obj;
       if (id != other.id)
           return false;
       return true;
}
```

Interface, java.lang.Comparable<T>, imposes a total ordering on the objects of each class that implements it. Lists (and arrays) of objects that implement this interface can be sorted automatically by Collections.sort.

int compareTo(T o) must also ensure that the relation is transitive: (x.compareTo(y)>0 && y.compareTo(z)>0) implies x.compareTo(z)>0. It is strongly recommended, but not strictly required that (x.compareTo(y)==0) == (x.equals(y)). 

java.util.Comparator  imposes a total ordering on some collection of objects. Comparators can be passed to a sort method (such as Collections.sort or Arrays.sort) to allow precise control over the sort order. The interface contains a method of comparator(T o1, T o2) that allows to compare two objects of the same type.

## Local Variable Needs to be Final or Effective Final in Anonymous Inner Class <a name="final_local_variable"/>

When you create an instance of an anonymous inner class, any variables which are used within that class have their values copied in via the autogenerated constructor. As the value has been copied into the instance of the anonymous inner class, it would look odd if the variable could be modified by the rest of the method - you could have code which appeared to be working with an out-of-date variable (because that's effectively what would be happening... you'd be working with a copy taken at a different time). Likewise if you could make changes within the anonymous inner class, developers might expect those changes to be visible within the body of the enclosing method.

Making the variable final removes all these possibilities .  

## Random Number <a name="random"/>

javax.crypto.SecureRandom relies on the system's source of randomness. The default configuration for the Sun security provider in the java.security file has the following:

```
#
# Select the source of seed data for SecureRandom. By default an
# attempt is made to use the entropy gathering device specified by
# the securerandom.source property. If an exception occurs when
# accessing the URL then the traditional system/thread activity
# algorithm is used.
#
# On Solaris and Linux systems, if file:/dev/urandom is specified and it
# exists, a special SecureRandom implementation is activated by default.
# This "NativePRNG" reads random bytes directly from /dev/urandom.
#
# On Windows systems, the URLs file:/dev/random and file:/dev/urandom
# enables use of the Microsoft CryptoAPI seed functionality.
#
securerandom.source=file:/dev/urandom
```
It is slower than the pseudo random of Math.random().