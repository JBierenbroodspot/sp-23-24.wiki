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

## Programming Mastermind

### Data Structures

To keep track of data in procedural programming we use records. We are going to
use these to keep track of the state of the game. The main state of the game is
the game board of course. This board consists of 10 rows and 4 columns. Next to
each row there's 4 additional places where the correctness of the code is 
indicated. This can be split into the following records:

1. Code record: Contains 4 colours.
2. Feedback record: Contains the states correct position, correct color, and \
   nothing.
3. Board record: Contains up to 10 pairs of Code and Feedback records, as well 
   as a secret code.

In C this could be defined as:

```c
struct Code {
    Colour[4] colours;
};

struct Feedback {
    FeedbackState[4] states;
};

struct Board {
    Code secret_code;
    Code[10] guesses;
    Feedback[10] feedback;
};
```

Above we mentioned two undefined types: `Colour` and `FeedbackState`. A possible
implementation could be the following:

```c
enum Colour {
    RED = 0,
    BLUE = 1,
    ORANGE = 2,
    ...
};

enum FeedbackState {
    NULL = 0,
    CORRECT_COLOUR = 1,
    CORRECT_POSITION = 2
};
```

Now this looks like proper coding practice, the only issue is that enums hold 
`int` values [insert source] which are 16 bits. Space is being reserved for 
65.535 unique values. This is, of course, a minute detail and in modern 
computers barely noticeable but consider the following points:

 * Considering the front-end and back-end should be separated as is common
   practice in software development. The C code would serve as the back-end in
   which case we could ask: To whom concerns the actual name of the colour? How
   each colour is displayed is up to the front-end, your enum might be called
   `RED` but the front-end will receive a 0 which it might interpret as blue.
   This could lead to confusion. 
 * Someone might want to be able to play Mastermind on their fridge. Fridges
   do not possess over the huge amount of memory that conventional computers
   have. The memory usage could be limited by using a `char` type rather than
   an enum.

For the scope of this project the bit-size of the colour types is negligible.
Using enums is probably the cleanest and most verbose way to implement this but
the back-end really shouldn't have to bother naming colours. Instead of using
enums we can do the following:

```c
typedef unsigned char Color;
typedef unsigned char FeedbackState;
```

The `Board` struct contains two arrays of `Code`s and `Feedback`s. We could join
these two using a `struct`. This way we can associate the two more clearly with
each other.

```c
struct Guess {
    Code code;
    Feedback feedback;
};
```

`Board` can be modified accordingly:

```c
struct Board {
    Code secret_code;
    Guess[10] guesses;
};
```

### Breaking up the Game

The game consists of the following steps:

1. A secret code is chosen.
2. A first guess is made.
3. The first feedback is given.
4. A second guess is made.
5. The second feedback is given.
6. ...
7. A tenth guess is made.
8. A tenth feedback is given.
9. The game is lost/won.

We can deduce four main phases from this:

1. Secret code phase.
2. Guess phase.
3. Feedback phase.

We can also define a main phase. This phase only serves as an interface between
the user and the three game phases. The main phase will handle input/output,
keep state and start the right phases at the right moments with the right data.
This also means that the three game phases will remain fully stateless. This way
there's no unexpected behaviour from the shared state being modified elsewhere.

Below we'll describe all steps in every phase.

#### Main Phase

1. Expect a secret code.
2. Get result from secret code phase.
   1. If input correct, notify, store result and go to step 3.
   2. If input incorrect, notify and go to step 1.
3. Expect a guess.
4. Get result from guess phase.
   1. If input correct, store result and go to step 5.
   2. If input incorrect, notify and go to step 3.
5. Get feedback from feedback phase then show and store it.
6. Check if player won.
   1. If player won, update game state and go to step 8.
   2. If player did not win, go to step 7.
7. Check if player lost.
   1. If player lost, update game state and go to step 8.
   2. If player did not lose, go to step 3.
8. Show game state.
9. End the game.

#### Secret Code Phase

1. Expect an input.
2. Verify correctness of input.
   1. If input correct, go to step 3.
   2. If input incorrect, return error.
3. Turn input into record.
4. Return record.
