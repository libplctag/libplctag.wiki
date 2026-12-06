# Bit and Boolean Handling

- [Bit and Boolean Handling](#bit-and-boolean-handling)
  - [Warnings](#warnings)
  - [Library Bit and Boolean Support](#library-bit-and-boolean-support)
  - [Bits in a Word](#bits-in-a-word)
  - [Booleans](#booleans)
  - [Bit Tags](#bit-tags)

## Warnings

Every PLC (and even every value type!) seems to have a different way of handling booleans and bit values.

## Library Bit and Boolean Support

The libplctag library tries to make this situation less painful with a set of data accessor functions that make 
it easier to access bit or boolean values.  However, you still need to know what the PLC is going to send you and
what you are going to send it when writing a tag.

## Bits in a Word

Using the `plc_tag_get_bit()` and `plc_tag_set_bit()` functions you can get or set a single bit in a tag's
data buffer.  The size of the buffer is the size of the tag.  *Note that when you update a single bit in a
tag and then write that tag back to the PLC, you write the _entire_ tag!*

## Booleans

Boolean values are trickier.   There are many values that can be treated as booleans.  Words, bytes and single
bits all are treated as booleans in PLCs.   Some tag types such as coils in Modbus PLCs and BOOL in Allen-Bradley
and Omron PLCs represent single values.   Here are some different implementations:

* Coils in Modbus.   These are single bits but are represented as a single byte value in the tag.  Set the value to 0 or 0xFF.
* The B data file in PCCC PLCs.   In PLC/5, SLC-500 and MicroLogix PLCs, the B data file contains booleans.  These are really just word (16-bit) values and each bit is a boolean flag.   If you read an element of the data file, `B3:4`, you get a 16-bit word back.  Writing it will overwrite all 16 of the bits/booleans in it.
* BOOL tags in ControlLogix, CompactLogix and Omron.   These are stored and transfered as single bytes.  
* BOOL arrays in ControlLogix, CompactLogix and Micro800.  On the wire these are type DWORD (0xD3) with a full 32-bit word for each BOOL, and a tag listing shows them that way.  A `BOOL[512]` lists as DWORD with dimension 512, and reading it with `elem_count=512` returns 512 32-bit words (2048 bytes).  Micro800 is assumed to be the same, but this has not been checked on hardware.  A Micro800 leaves BOOL arrays out of its tag listing.
* BOOL arrays in Omron.  These are type BOOL (0xC1) with the bits packed, 8 to a byte.  A read returns whole 16-bit words: 6 BOOLs come back as 2 bytes, 13 as 2 and 17 as 4.  When the count is not a multiple of 16, the unused bits at the end hold garbage, so mask them off.  Reading one element, such as `myBoolArray[3]`, returns one byte, still type BOOL (0xC1).
* BOOL fields in UDTs in ControlLogix, CompactLogix and Omron.   These are stored as single bits in hidden USINT (single byte) fields in the UDT.   You need to look at the UDT definition (read `@udt/nnn` with `data_format=json`, or run the `list_tags_cip` tool, to get this data) to find out the offset in the UDT of the hidden field and the offset of the bit in that hidden field.

## Bit Tags

The library understands common notation to indicate that you are accessing a single bit in a tag.  

PLC/5, SLC-500 and MicroLogix examples:
* B3:0/4 - access bit 4 (the _fifth_ bit counting from zero) in data file 3, word 0.
* N7:13/9 - access bit 9 (the _tenth_ bit counting from zero) in data file 7, word 9.
* L19:4/28 - access bit 28 in data file 19, double word 4.

The special `/x` syntax tells the library that this is a single bit tag.   The rest of the tag name tells the library and the PLC where that bit is found.

ControlLogix, CompactLogix and Omron examples:
* myDINTag.4 - access bit 4 (counting from zero) in the tag.

These tags are treated specially by the library.   They become _bit tags_.   Only the single bit indicated
is used.   Using _any_ of the data accessors to set or get the value of the tag results in reading either 1 or 0,
or writing a 1 or 0 to the bit.  When such a tag is written to the PLC, a mask is sent that sets the single bit
to 0 or 1 but leaves all other bits alone.  Thus writing to `B3:0/7` is safe as it will only update bit 7.

The exception is a ControlLogix or CompactLogix reached through its PCCC mapping (`plc=logixpccc`).  Rockwell does
not support the PCCC read-modify-write commands on that mapping, so no mask can be sent.  A bit write there writes
the whole word from the tag's buffer, and the other bits are whatever the tag last read.  Call `plc_tag_read()`
right before setting the bit and writing it.  Even then the write is not atomic: a change another client makes to
the same word between your read and your write is lost.

When using a non-bit data accessor to write a value, the only values that matter are zero and non-zero.  Calling `plc_tag_set_int16(tag_id, 0, 42)` on a bit tag will set the bit value to 1.  Calling `plc_tag_get_int16(tag_id, 0)`  will return 1 if the bit is set and 0 if it is not set.

