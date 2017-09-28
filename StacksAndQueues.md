### Stacks and Queues.

#### Lab :

1.
    a. Prompt the user for some positive integers, until -1 is entered. Using a stack reverse the
    integers. A sample user session might look like :

    ```bash
    Enter some integers for me to reverse :
    10
    18
    30
    90
    -1

    The integers reversed are : 90, 30, 18, 10
    ```

    b. Have the output be exactly : `The integers reversed are : 90, 30, 18, and 10`
    You somehow need to detect the last integer, and then include the word 'and'.


2.
    a. Code and Thoroughly test the delimiter matching algorithm we went over in class.
    If something is wrong we should generate an error message, just like a compiler would
    do. Identify which delimiter is missing for an error. Do this for just one line of input
    which you can hard code. For example :

    `(a + b[(x+y)] + 10)` would be okay since all the delimiters match.


    b. Do all of the queue problems below first! Then you can do :

#### Level 2 :

Incorporate Java comments and character strings into the delimiter checking
program, so that any delimiter within a comment or character string is ignored.

For example,

`// an (easy) comment where the parentheses are ignored`

OR

`" an (easy) string where the parentheses are ignored "`

Have multiple lines in your input. You can hard code it as one long string with new lines
( \ n ) inside the string. The input lines could be like a real java program.

#### Level 3 :

The comment delimiter `/*` should be matched with a `*/`.

Any delimiters inside should be ignored.


### Queues.

Question: What is a deque?

Exercise: 1. See if you can think of examples in 'Nature' of stacks and queues.

#### Lab :

1. Use the methods for stacks and queues developed in the text to write new methods that
will do each of the following tasks. Test each one thoroughly.

    a) Move all the entries from a stack into a queue.
    b) Move all the entries from a queue onto a stack.
    c) Empty one stack onto the top of another stack in such a way that the entries that were
    in the first stack keep the same relative order in the other stack.
    
2. Write a method that will read one line of input from the keyboard. The input is supposed
to consist of two parts separated by a colon `:`. As its result, your method should produce
a single character as follows :

    ```
    N   No colon on the line.
    L   The left part (before the colon) is longer than the right.
    R   The right part (after the colon) is longer than the left.
    D   The left and right parts have the same length but are different.
    S   The left and right parts are exactly the same.
    ```

		Examples :

		   Input           Output

		   SampleSample       N

		   Left:Right         R

		   Sample:Sample      S

Use a QUEUE to keep track of the left part of the line while reading the right part.

