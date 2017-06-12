Bit streams grow from right to left from position 0, the least significant position in the bit stream. Reasons for this:

1. Lets least sig bit be RHB, most sig be LHB. Matches how we write number on paper with more sig column the leftmost column.
2. By numbering bits starting from RHB, the value of a bit stream can easily be computed as the sum of each bit position times the appropriate power of two: b(i) * 2^i, for i = 0 to i = n - 1.
3. Parabix requires this orientation to make carries work. Consider abcdefg. 1:1 mapping to bit stream using the "build right to left" approach would be gfedcba. If we process bit stream using addition bits get carried from right to left, which means they get carried forward in the file. That's what we want

For more on bit numbering, see https://en.wikipedia.org/wiki/Bit_numbering

### Example of implications of this strategy

Reading CSV file, creating PEXT marker stream.

a,c,12345

Read file from left to right, just like normal. Process first character, see it's not a `\n` or `,`. That means we'll add a 1 to the PEXT ms. This first set bit will become the least significant bit of our index marker stream, we'll number it bit 0.

1

Next character we read, ',', is a delimiter. We append another a 0 bit to the idx stream. Since the stream grows from right to left, we append the 0 on the left of the 1. Now, the 1 bit is still the least significant bit. The 0 bit is the most significant bit, and we number it bit 1. Here's the idx stream now:

01

Continue this process eventually we get 

111110101

This may appear backwards. Don't panic. When we load this stream later, we start processing at the least significant bit position on the RHS. These bits happen to encode information that correspond to the start of the file, so we're ok in terms of file/bit stream order. Further, it's actually easier for us to start processing at the RHS of the bit stream.  We can count forward zeroes etc without having to worry about the length of the bit stream, which we would need to consider if we were processing the bit stream from left to right.