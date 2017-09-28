Lab : Linked Lists

Use the Java LinkedList class to write a dynamic string package consisting of the routines described below.

Dynamic String Routines : Please note that for this lab only,
**ALL** strings below are really a `LinkedList` of `char` values.
That is how you will represent the string.

1. `ReadString()` -- reads in a string from the terminal.

2. `WriteString(LinkedList)` -- writes a `LinkedList` to the terminal.

3. `clear(LinkedList)` -- initializes a `LinkedList` to null (empty).

4. `len(LinkedList)` -- returns the length of a `LinkedList`.
Use an `Iterator` for this method.

5. `equal(LinkedList, LinkedList)` -- tests whether or not two `LinkedLists` are equal.
 Use two Iterators for this method, one for each list.
 
6. `Concatenate(target, LinkedList)` -- concatenates a copy of
the `LinkedList` onto target `LinkedList`

7. `insert(target, LinkedList, start)` -- inserts a copy of the
`LinkedList` into `target` LinkedList after position `start`

8. `search(string,target,start)` -- searches for the first
occurrence of `string` in `target` LinkedList starting
at position `start`. Returns the `index` where string begins in
target (if it is found) or -1 if it is not found.

9. `delete(LinkedList,start,span)` -- deletes a portion of a `LinkedList`
starting at position start for a length of `span`

10. `substring(target, LinkedList2,start,span)` - `target` LinkedList is
assigned a portion of `LinkedList2` starting at position `start` for a length of `span`.

Routines should be written in the order listed as time allows.
The main program should accept commands (which may be entered
as a single letter for simplicity) and process each command until the QUIT command is entered.

Assume 3 strings are available for manipulation: `A`, `B`, and `C`.
A, B, and C are really the names of three different linked lists, which 'represent' three different strings.

NOTE : In a string for this lab, 'each character becomes a node'! The whole string is a linked list of these nodes.

Sample Terminal Session (* user input is in capital letters *)

```bash
enter command->R     (* read in string a *)
enter string name ->A
enter text ->KNOWLEDGE HAS OR

enter command->R     (* read in string b *)
enter string name ->B
enter text ->GANIZING POWER

enter command->C     (* concatenate b to a *)
enter target ->A
enter string name ->B

enter command->W     (* write out string a *)
enter string name ->A

KNOWLEDGE HAS ORGANIZING POWER

enter command->Q     (* user quits program *)
```

**Extra Credit:**

Only if time allows. For the user interface above, use a GUI user interface.
