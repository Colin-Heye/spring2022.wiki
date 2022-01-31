Colin Heye
Reading Journal - Number Systems
1/13/2022

Number Systems — Decimal, Binary, Octal and Hexadecimal
-Mathematical bases(radix) is a collection of digits and/or letters used to represent a system of counting. 
Base 10 (Decimal) — Represent any number using 10 digits [0–9]
Base 2 (Binary) — Represent any number using 2 digits [0–1]
Base 8 (Octal) — Represent any number using 8 digits [0–7]
Base 16(Hexadecimal) — Represent any number using 10 digits and 6 characters [0–9, A, B, C, D, E, F]
-The value of zero: The decimal system relies on 0. For example to write 150 you need a 0 to represent a value of a base 10, in this case 100. 
-Fundamental rules of a number system: Counting up when you use all your symbols add one digit to the left and a 0 on the right. Once you finish using all your symbols again replacing the 0, add 1 to the digit to the left and put a new 0 on the right. Once your rightmost number runs out of symbols replace that with a 0 and add another 1 to the left. (Each number from right to left is multiplied by 10)
-Binary systems work in the same way, but with only 2 symbols, 0 and 1. For example: 00, 01, 10, 11, 100, 101, 110 111, 1000, 1001.  Since it is based on a two number system each position is worth double then the digit to its right. Reading decimal based number systems is very similar to reading binary, you follow the same rules. For example 101 breaks down to 1= 4, 0=0, 1=1. 1+4 =5 making 101 = 5 in binary. Applying the same rules to any other type of number system ( Hexadecimal, octal.). The only difference is the number of symbols used in the system, and the multiplication of each base. 
Hexadecimal Notation
-Hexadecimal used not only digits 0-9 but characters A-F, which in total means there are 16 different possible values.  Uppercase or lowercase letters can be used. Examples of this system can be seen in both Java and C which use )x or )X to represent hexadecimal. 
-To convert binary numbers to hexadecimal, first split the binary into 4 bit groups. If the number of bits isn't divisible by 4, add 0 to the left most group. Examples of converting hexadecimal to binary and binary to hexadecimal. (Ex : 0x39A7F8):
 
 
 
Signed and Unsigned Numbers
-Binary numbers are used in computers as bits to store and process information.(0 or 1). 
Ex of converting a number to binary(59):
	1	1	1	0	1	1
	2^5     2^4       2^3     2^2      2^1      2^0

Word- Is a unit of data with a determined bit length to allow a cpu to process its entirety in one go. Hence why in more recent years as cpus have gotten faster we have gone from 32 systems to 64 bit systems, in which the word size has increased to 64 bits. Here is an example of 111011(59)  as a 32 bit word.

As shown the right most bit is of least significance whilst the opposite is true for the left most bit. With this word we represent a 2^32 bit pattern, or in other words numbers 0 to 2^32-1(4,294,967,295).
- Unsigned encoding, which just means that each number in our range of 0 to 2^23-1, will be able to correlate to its own unique bit pattern. (Ex: with 2 bits the number range would be 0 to 2^w-1.)
-However since computers can process both positive and negative numbers most computers use Two complement encoding, This means that the most significant bit(left most) has a negative weight, so every negative number should have a 1 in the left most position(AKA: sign bit). 
-Zero Extension, This is used to convert lower bit unsigned numbers to higher value but numbers. This is as simple as filling the leading bits with 0s. For example a 16 bit number can be turned into a 32 bit number by adding 16 0s to the front side of the 16 bit number.
	To do the same with a two’s complement number we use Sign Extension, To do this repeat the sign bit of the short bit version to the left, until reaching the desired higher bit. For example, to bring a 16 bit number into a 32 one, you would simply repeat the sign bit of the 16 bit number 4 times to the left. 
Binary Numbers and Base Systems as Fast as Possible
Computers use a binary system of two symbols to represent electricity being on or off. For our number system we use a decimal system. This is a base 10 system. There can be any variety of systems and some are less efficient than others. We use positional notation to keep these systems from having a crazy amount of symbols. Positional notation is the act of using your base for multiplication as move from the right to left most digits, and the act of adding 0 and 1 right and left when counting. Since we have already used base 10 for so long we continue to use it, even if systems like base 6 might be more efficient for a variety of reasons. Urls use these base systems to create a lot of unique identifiers for sites. The random characters in a url represent a one large number used to uniquely identify that exact page and url. 


 
 
