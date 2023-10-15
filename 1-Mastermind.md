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
> 5. C++ standard library headers (without file extension), e.g., `<algorithm>`, `<cstddef>`Add.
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

| entity    | convention |
| --------- | ---------- |
| files     | snake_case |
| functions | snake_case |
| types     | PascalCase |
| variables | snake_case |
| constants | snake_case |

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

### Architecture

Before we think of what is required to implement the game it is important to
decide what architecture this implementation is going to be based on, to ensure
coherent documentation that does not use multiple names to refer to the same
concept (which may still happen as proof-reading is not a given).

The idea of the design is that it will revolve around a single state object,
this state object is a piece of data which contains everything that is required
to know for the program to do whatever it is supposed to do. If, for example,
this state is stored in a physical location and transported to another system
running the same program with no prior knowledge of how this specific state was
conceived, then the actions the program takes based on the state are exactly the
same as the actions the original program would have taken at the point in time
which the state object was taken from.

The program consists out of four components: A state object, a messaging layer,
an IO layer and several independent procedures.

| Component | purpose |
| - | - |
| IO layer | This will be the entry point for anything that is not the program itself. The most obvious example for this layer is a (Graphical) user interface. This layer provides a way of interacting with the program for the program to gather input data. This component can be made aware of the state object but cannot directly modify it. |
| Messaging layer | This layer is the core of the program. It contains a sequence of procedure calls and handles communication between the state and the other components. This layer owns the state object and has full reading access to its contents but can only modify the state through procedures. This layer will also facilitate communication between the IO layer and procedures, or between procedures and procedures. |
| Procedure | A procedure is only given the information required to perform a specific task, and will do so without side effects. A procedure must be fully independent from any kind of state or context, meaning that a procedure should finish a task with the required information without any prior conditions having to be met. A procedure is the only component capable of writing to the state object but it does not have read access to the state object, only through pointers to arrays which may or may not be part of the state object. |
| State object | The state object is a snapshot of the accumulated successful results of all steps taken within the program from the first time it is run until any specific step in the sequence of possible actions taken by the program. The state object should only contain enough information to resume the program as normal, figuring out what steps have been taken before is not strictly necessary. |

### Data Structures

For a game of Mastermind we want to keep track of two main datatypes. One is an
array of elements representing a code and the other is an array of elements
representing the feedback of a code respective to the hidden secret code. If we
want the user to be able to choose the length of the code then both of these
arrays are going to be of variable length. Now variable length arrays (VLA)
appear to be a touchy subject among C developers.

VLA's are a very powerful and useful concept but it has some constraints. If we
want to define a variable type then this can only be done inside a block scope
meaning that we'd have to redefine the type in every new scope, requiring us to
pass the size of the array together with the array itself. We can define an
incomplete type in the file scope which would mean that with
`typedef int Code[]` we can only say that it is, in fact, an array but says
nothing about its size, it is also not possible to store multiple of these types
in a `struct`.

We can imagine there being three ways to approach this problem. Firstly we could
ignore any kind of type aliasing and define types by how they are used rather
than how they are defined. Meaning that if a code is going to be just an array
of 4 integers and the feedback is also just going to be an array of 4 integers
then there's no way to distinct between them. A function written for the code
will work on feedback and vice versa. This is essentially the case when the
types are aliased as well but in that case the developer can see that a type is
being cast to another.

Another possibility is alias the types as a single element, e.g.
`typedef int Code` instead of `typedef int Code[]` and specify the size of the
array every time the array is used. This resolves the ambiguity problem although
technically it is semantically incorrect as `foo` in
`typedef int Code; Code foo[4];` translates to "A pointer to an array of 4
Codes". Of course we could also pretend variable length arrays do not exist and
define everything as a pointer, which works perfectly fine but might make the
code hard to read.

Before we can decide how to approach this issue it is important to know where we
want the program to live, do we want it to live entirely on the stack or do we
want it to live entirely on the heap, a hybrid approach perhaps? In theory this
question is quite easy to answer, mostly. Since we do not know the size of the
datatypes during compile time we most likely will declare most of the defined
datatypes on the heap. One of the biggest disadvantages using the heap over the
stack that is often mentioned is that heap memory is slower to allocate but this
could theoretically mostly be evaded if we simply take advantage of the
predictable size of the game. Imagine if we used a constant size of 4 code width
by 10 guesses then we could easily calculate the entire memory size of the game
using the following formula: $y = 11(x * c) + 10(x * f)$ where $x=4$ and $c$ and
$f$ are the size of a single code and feedback element respectively. This means
that as soon as $x$ is known it is possible to allocate all the memory required
during the entire duration of the game at once.

The approach to the code and feedback type definitions that works best with this
solution is by defining the type as a single instance of the type it aliases.
For code this would look like:

```C
typedef unsigned int Code;
```

The reason why this works best is because this way we can make use of
*variably modified types*:

```C
void some_function(int size, Code bar[size]);
```

Now it is thoroughly clear that `bar` is an array of `size` amount of `Code`
values. `unsigned int` as the type for `Code` is more than fine because it is
irrelevant to give any deeper meaning to the values, the only thing that matters
is that the following statement is true:
$\forall x \in C ((x = x) \rightarrow (\forall y \in (C - x) (y \neq x)))$. For
the feedback it is probably useful to give some sort of meaning to different
values. For this we could use an enum:

```C
typedef enum Feedback {
    WRONG = 0,
    ALMOST,
    CORRECT
} Feedback;
```

After which it can be used the same way as `Code` when it comes down to passing
arrays to functions. We have now defined the core datatypes and how they are
going to be implemented, every following datatype will be a composite type
containing these types. This means that those types can only be declared in a
scope where the width of the game is known, we'll call these the storage types
as moving even the type around anywhere that is not its declared scope is
hassle. The only purpose of these storage types is to give a name to specific
structures to make development and explaining what's going on easier.

The first storage type is the one we are going to use to keep track of every
round. It simply contains a single `Code` and a single `Feedback`. We can also
define the following constraint: A `Round` exists if there's a `Code` to
populate it's `guess` slot, the feedback will follow but is not immediately
guaranteed. That means it should be possible to assume that there is a guess
present but feedback should be checked for existence. The `struct` `Round` could
look like this:

```C
typedef struct Round {
    Code guess[width];
    Feedback feedback[width];
} Round;
```

Finally we can define the storage type that essentially stores the entire game
from start to finish. We'll call this type the `GameState`. For this type we'll
need another external variable, because of this we are going to refer to the
amount of elements in the `Code` and `Feedback` arrays as the game width and the
amount of rounds that can be played before the game is over as the game length:

```C
typedef struct GameState {
    Code secret_code[width];
    Round game_rounds[length];
} GameState;
```

### Breaking up the Game

The game will be designed in a way where the game exists out of multiple phases.
Each phase will exist out of a sequence of procedures according to the following
principle: Obtain data > verify data > store data. Data will usually be obtained
through some kind of user interface but can also be created by some sort of
algorithm native to the program. Obtained data and data that is being verified
live on the stack whereas stored data lives on the heap. This is to make sure
the game state is not polluted with incomplete or corrupted data. This means
the obtain and store actions should both be in the same scope as the data that
is being processed. To accommodate this most functions will be written in a way
where the result is written to a predefined buffer.

A typical game of Mastermind roughly consists of the following steps:

1. Game starts.
2. A secret code is chosen.
3. A first guess is made.
4. The first feedback is given.
5. A second guess is made.
6. The second feedback is given.
7. ...
8. A tenth guess is made.
9. A tenth feedback is given.
10. The game is lost/won.
11. The game ends.

We can deduce three main phases from this:

1. Secret code phase.
2. Guess phase.
3. Feedback phase.

The board of a physical copy of Mastermind can typically not be configured but
ours can. To facilitate this we'll also add another phase: setup. In this phase
the game is configured and initialized to be ready to play. Lastly, we can add
a teardown phase to match the setup phase. This phase clears allocated heap
memory among other tasks.

#### Abstraction Layer

The phases mentioned before will provide all the building blocks required to
complete a game of Mastermind and can be used by any external service in any
order to play the game. We will add an additional layer that will act as an
interface to the different components will be implementing, these components
are: the game, the database and the frontend (Note: we do not have an actual
database just memory). This layer will perform the following steps:

1. Call one or multiple setup functions.
2. Use the results from the previous step to allocate heap memory.
3. Call a function to obtain a secret code.
4. Store the secret code into memory.
5. Call a function to obtain a guess on the code.
6. Store the guess code into memory.
7. Obtain and store feedback into memory.
8. Check if win/lose conditions have been met.
9. Call one or multiple teardown functions.

Steps 5 through 8 are repeated until a win or lose condition has been met.

These steps very specifically mentions a-specific functions. This is
because in C it is possible to pass pointers to functions which means that, as
long as it matches the required signature, any desired function can be used.
This means that this abstraction layer can be used independent of implementation
with minimal change to the code.

##### Communication Between Layers

It is important to think about how different layers are going to communicate. We
want the more secure-ish back-end to verify the inputs based on the rules but
the middle layer has to somehow be able to communicate this back. This can be
possible be solved through the natural flow of things, for example: If a user
interface has a `enter_settings()` function then it could be logically deduced
that if this function is being called twice in a row then there must have been
spmething wrong with the inputs. The downside is that there's only implicit
communication between the fron-end and back-end, meaning that if the function
that is logically next in the sequence of functions to be called then it can be
assumed that nothing went wrong. Although this might work, it is too reliant on
trust. The front-end has to trust that the back-end is flawless because if it is
not then there will be no way to communicate this back, resulting in a broken or
corrupted game.

Another solution could be some kind of communication object. The front-end
queries the user for the required input, this will be passed to the back-end
which will verify the input and once a result is present a status code will be
passed onto the front-end. These status codes could be as simple as `INPUT_OK`
or `CODE_INVALID` as it is the fron-end's job to interpret these. This means
that these functions need an additional parameter to accomodate these status
codes. Using this solution the flow of the program would looks like the
following:

1. A front-end function is being called, the abstraction layer inserts whatever
information is required along with status code `NO_STATUS` or something like a
pointer to void (in c++ called a `nullptr`).
2. The front-end reads the status code and knowns nothing has gone wrong, a
normal message asking for a code appears to the user.
3. The user submits their input, the front-end has to do no/limited verifying
and sends it to the back-end (by simply returning the result).
4. An error has been found in the input and the creating of the code has been
aborted, the status code `CODE_INVALID` is returned and cached.
5. The abstraction layer get's a no-go and repeats the last function call the
exact same way it has done before but this time the status code contains an
error rather than a `NO_STAUS`.
6. The front-end reads a `CODE_INVALID` status and displays a message
accordingly.

The following enum would be required:

```c
typedef enum StatusCode {
   NO_STATUS = 0,
   CODE_INVALID,
   CRITICAL_FAILURE,
   ALLOCATION_ERROR,
   ...
} StatusCode;
```

These codes can be added easily although it would not be advisable to remove or
aloter codes once they have been used.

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

For this phase we need to know the following 3 variables: the game width, the
max value of `Code` and whether duplicate values are allowed. We will also need
some kind of input that can be processed into a secret code. To do this in an
implementation independent way we will say that the obtain function is a that
takes any number of input variables and spits out an array of integers. This
moves the responsibility of cleaning and interacting with IO to whatever
interface is desired. Additionally we will need to supply a pointer to the heap
location where the array will end up once processed.

1. Core implementation:
   1. Obtain game width, max value, duplicates allowed, array of unsigned
      integers and a pointer to an array of Code of the same size.
   2. Verify input is correct (Goto 2.1):
      1. If false, goto 1.5.
   3. Turn input into record (Goto 3.1).
   4. Store record (Goto 4.1).
   5. Return status code.
2. Verify input:
   1. Obtain game width, max value, duplicates allowed and array of integers.
   2. Check if all values are above 0 and below max value:
      1. If not return false.
   3. Check if duplicates allowed.
       2. If false, check has duplicates (goto 5.1):
          1. If true, return false.
   4. return true.
3. Turn input into record:
    1. Obtain game width, an array with verified unsigned integers and an empty
       Code array of the same length.
    2. For each index in the length of both arrays:
       1. Cast unsigned integer at index to Code.
       2. Put converted Code at index of Code array.
4. Store record:
    1. Obtain game width, pointer to Code array in heap and a pointer to the
       converted array in stack.
    2. Copy converted array into heap array.
5. Check for duplicates:
   1. Obtain game width and an array of integers.
   2. For each index i in the range 0 to game width - 1:
      1. For each index j in the range of i + 1 to game width:
         1. Check if array at index i is the same at index j:
            1. If true return true.
   3. Return true.

Using these steps we can define the following functions:

```C
/** game.h */
bool init_secret_code(size_t game_width, 
                      unsigned max_value, 
                      bool duplicates_allowed, 
                      const int input_arr[restrict game_width], 
                      Code secret_code[restrict game_width]);

void store_code(size_t size, 
                const Code source[restrict size], 
                Code dest[restrict size]);

bool has_duplicates(size_t size, const void arr[restrict size]);

/** _code.h */
bool int_is_code(size_t size, 
                 unsigned max_code, 
                 bool duplicates, 
                 const int input[restrict size]);

void int_to_code(size_t size, 
                 const int source[restrict size], 
                 Code dest[restrict size]);
```
