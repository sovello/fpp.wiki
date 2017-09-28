### Hash Tables

**Lab :**

Use the sample code from HashTableSampleCode.zip

Read some data into the hash table.  You can hard code this.  The key is the name field.  Assume that the names are all unique.  The value field is the phone number.    Both are of type String.

For example :
    ```
    John Smith   641-472-1111
    Julie Woods   641-472-2222  etc.
    ```
    
Insert about ten of these Entries

1. Print each index value in the hash table followed by all the key fields
(names) of the entries stored at that index.

2. Write a method that counts the number of elements in
the hash table by traversing the hash table and the `LinkedList` chains.  Test it Thoroughly!

3. Write a method that returns the number of elements
in the longest `LinkedList` chain.  Test it!

4. Write a method that returns the number of array cells that
are still empty.  Test it!

5. Try to insert a duplicate value for the name field.  Have your program
print out an error message in this situation, and then continue.

**Level 2 :**

6. Allow the user to enter a name and search to see if that name is found in
the table.  If not, print not found; if found, print the name
and phone number. Do this in a loop until the user signals to quit.

Extra Credit Labs :
1. Write some of your previous programs from above using standard
`Java` classes, for example :

    a. Insert some names and phone numbers into a `HashMap` object.
    Then figure out how to iterate  over ALL of the data, and print all the names and phone numbers out to the screen.
    b. Try to do some more of the work above using a `HashMap` object.