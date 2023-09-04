# Notes

## Language

Python is the programming language I am most comfortable with, evidently it is 
also the recommended language to use. However, with Python being the language I
use most often it has become rather dull to me. That is why I'd like to use a
different language. The language I have chosen is the C programming language.

C supports records in the form of `struct`s:

```c
struct Record {
    int num;
    float decimal;
};
```

as well as procedures in the form of functions:

```c
int add(int x, int y) {
    return x * y;
}
```

The downside to C is that it is, compared to languages such a Python, quite 
low-level. The upside however is that the code can be written in a resource
efficient manner.

## Code Review

A personal preference for code conformity are the Google style guides. They are
available for many languages, give explanation for why certain rules are there
and I like the aesthetic. The only issue is that there is no Google style guide
for the C language. There is, however, a style guide for the C++ language. With
C++ being a superset of C many things are similar and, in theory, most style
rules should be able to be applied to C as well.

The following rules are taken from the [Google C++ style guide](https://google.github.io/styleguide/cppguide.html):

### The define guard

To prevent the same code being included multiple times a define guard is added.
They are written in the following format:

```c
#ifndef <PROJECT>_<PATH>_<FILE>_H_
#define <PROJECT>_<PATH>_<FILE>_H_

...

#endif // <PROJECT>_<PATH>_<FILE>_H_
```

These are only added to header (`.h`) files.

### Names and Orders of Includes

The Google style guide gives the following as the recommended order for 
inclusions:

> 1. dir2/foo2.h.
> 2. A blank line
> 3. C system headers (more precisely: headers in angle brackets with the .h extension), e.g., <unistd.h>, <stdlib.h>.
> 4. A blank line
> 5. C++ standard library headers (without file extension), e.g., <algorithm>, <cstddef>.
> 6. A blank line
> 7. Other libraries' .h files.
> 8. A blank line
> 9. Your project's .h files.

Rule 5 will be ignored of course.

### Writing Short Functions

The style guide calls for writing short and focussed functions. I usually add a
personal constraint to this rule as well. I try to write functions in such a way
that the name of the function can describe (almost) everything that is going on
inside. For example:

```c
float multiply_and_divide_by_three(int first, int second) {
    return (first * second) / 3;
}
```

In this particular case the name might seem a bit redundant and that is by 
design. The reason for this is consistency, it would be ugly to combine 
functions with the descriptive naming style with another naming convention.

### Naming Conventions

| entity    | convention  |
|-----------|-------------|
| files     | snake_case  |
| functions | snake_case  |
| types     | PascalCase  |
| variables | snake_case  |
| constants | kPascalCase |

### Documentation

Functions, types and modules are documented using the following convention:

```c
/**
* Short single-sentenced description.
* 
* Optional block of description.
* 
* Any additional info such as errors, examples of usage hints.
*/
int main() {
    // ...
}
```
 