# Turning Arrays Into Strings

## The Problem

When trying to turn an array into a string in C there's a slight issue. The 
string needs to stored in memory. This is no problem if the resulting string is
known beforehand. In that case a contiguous block of `x` amount of characters 
can be reserved which then can be populated with the required data. This,
however, changes when the length of the resulting string is unknown beforehand.

To visualize the problem we could imagine some `char`-sized memory addresses
that start at address 1 and increments with one every `char`. Let's say create
a `char` pointer to address 1. We could populate address 2 with another char by
incrementing the pointer. Now imagine there being different data at address 10.
If we need to add more `char`s than available space then we cannot simply just
overwrite the data at address 10 and we also want our string to be contiguous.
In this case it would mean that the entire string needs to be copied to another
address that does have enough available space.

## Possible Solutions

### Estimating Required Space

We could gather as much information as possible beforehand and try to estimate
the largest amount of space that this string could possibly occupy. This could
be fairly complicated if we work with dynamic arrays.

### Linked Strings

This solution might be a bit less conventional but none-the-less interesting as
a concept. We could create a `struct` containing the following things: a pointer
to the same type and a pointer to an array of characters. This will make it act
like a linked list of strings. There's no practical reason to do it this way,
it would fragment memory and there could a significant overhead from retrieving
the data through pointers. Although this does guarantee a fully dynamic way to
handle gathering multiple strings to print out as a single string.

Since the main purpose of these linked strings is to be printed out we could add
the functionality to iterate over all strings and printing these until a 
`nullptr` is found.
