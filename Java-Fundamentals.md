### Literals and Bitwise operators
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

### Java character and string encoding

The char data type is a single 16-bit Unicode character. It has a minimum value of '\u0000' (or 0) and a maximum value of '\uffff' (or 65,535 inclusive). When chars are "serialized" using UTF-8, they may produce one, two or three bytes in the resulting byte array.

Java strings are encoded in memory using UTF-16. Unicode codepoints that do not fit in a single 16-bit char will be encoded into two 16-bit code units called surrogate pairs. String.length() is equal to the number of 16-bit Unicode characters in the string. A surrogate pair, though representing a character in the real world, will be counted as two characters in java.

Platform default encoding will decide how the string will be represented by a byte array in case the default string.getBytes is invoked. Hence it is a good practice to specify the character encoding in getBytes() or new string(byte[], charset) to avoid the uncertainty introduced by the platform dependency.

[Show example](https://github.com/bwsoft/athena/blob/master/athena/src/main/java/com/bwsoft/athena/misc/CharEncoding.java).

See also
* [UTF-8 - Wikipedia](https://en.wikipedia.org/wiki/UTF-8)
* [UTF-16 - Wikipedia] (https://en.wikipedia.org/wiki/UTF-16)