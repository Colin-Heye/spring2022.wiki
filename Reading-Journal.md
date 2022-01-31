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

Colin Heye
Reading Journal - Processors
1/31/2022

 CPU(Central processing unit) executes instructions, coordinates inputs and outputs, and performs calculation. The speed and size of these operations greatly determines the performance/power of the computer. Motherboards come equipped with tiny electronic chips(chipset). These chips are made with precise and detailed specifications to work in turn with the cpu and motherboard. 
Processor speeds are measured in gigahertz.(cycles per second, 1 cycle = 1 hertz) One billion cycles per second is equal gigahertz(1GHz)
	-The original pc CPU the 8088 microprocessor ran at 4.77MHz
Processor speeds require you to keep data flowing into the processor. To hold temporary data, calculators, orintructin a cpu uses a register. This data and instructions usually come from the main memory, hard drive or chase memory. Cache memory is an extremely fast memory type created to help increase the performance and speed of cpu operations. The more data being continuously flowed into the processor the better the cpus efficiency will be. This is why cache memory is so important, it provides extremely fast access for the cpu. If the data cannot be found on the cache it will look at the motherboard ram, then the hard drive. Going from fastest to slowest order. Caches have different types. (1.1: cache memory integrated into the processor)(1.2: Cache in the processor packaging but on a part of the cpu)(1.3: Found in more powerful processes in the cpu housing or motherboard) The more cache memory a system has in general will show an increase of system performance. However since performance is determined by a multitude of factors this is not always the case.
The motherboard generates a clock to control the transfer of 1s and 0s to the cpu. A clock cycle can be represented as a sine wave. With early computers data was only transferred 1s per cycle, however that limit has been continuously broken. 
Video is often a big bottleneck for computer performance. Due to this, separate video adapters containing gpus are purchased and used. Lots of cpus have integrated graphic processing units within the cpu, however these are often ineffective. CPUs contain a multitude of core processors, whilst gpus boast hundreds of smaller processors. This means when used for video they take the load of the cpu and can also be used for general purposes to increase system performance not related to video. Multiple gpus can be used in a computer. 
CPUs tend to heat up quite a bit when in use. Keeping your processor cool and within safe temperatures is vital to increase its lifespan and performance. Nowadays you would be hard pressed to find a cpu that would heat up enough to fully kill it. Systems are inplace to turn off systems not in use, and bottleneck the performance. However if that still isn't working the majority of modern day cpus will just simply turn off when too hot. CPU fans work in tangent with heatsinks to pull heat away from the cpu and blow it out of the computer. Thermal paste is a type of paste used in between cpus and heatsinks to promote thermal transfer and make them harder to separate. 
As I previously mentioned, chips on the motherboard work in tangent with the cpu. This is collectively known as a chipset. Chipsets control the maximum amount of MB memory, type of ram chips, and different essentials like what type of PCIe the computer supports. 
The throughput of a pipeline's cpu is hard to predict, with long flows of data being more likely to cause problems.
I need more disk storage as my ssd is full and my ram is fine as of the moment. 

 
