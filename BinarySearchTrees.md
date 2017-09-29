### Binary Search Trees

Question: Draw by hand the binary search tree when we insert the following key’s
into an empty tree:

    a. 15, 12, 9, 56, 1, 16, 19, 22, 3, 100, 2, 25
    b. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
    c. 10, 9, 8, 7, 6 ,5, 4, 3, 2, 1
    d. Give the order of the nodes that are visited during
    preorder, inorder and postorder traversal from the tree of part a.

**Lab:**

You can get the sample code by clicking the link to the file
[MyBST.java](../../tree/master/W3D3-BinarySearchTree/MyBST.java "Sample Code")

In class MyBST write the following methods :

1. First write a Mainclass that creates a MyBST object and inserts a few Nodes into the Binary Search Tree.

2. Call the current method printTree from main. Verify that it works correctly.

3. Write a pre-order traversal of the method printTree. Call it from main to see if it works.

4. Write a post-order traversal of the method printTree. Call it from main to see if it works.

`A little harder :`

5. Write the method `countnodes()`. The method `countnodes()` should return the number of nodes in the tree.

6. Write the method `countleaves()`. The method `countleaves()` should return the number of leaves
(nodes that have no subtrees) in the tree.


Extra Credit Labs :

1. Write some of your previous programs using standard Java classes, for example :

    a. Insert some nodes into a binary search tree using the `TreeMap` ( it implements a Red-
    Black tree) class. Then use the `entrySet` method to get back a `Set` version of the `TreeMap` which
    you can Iterate over, and get ALL of the data. You can:

    1. Count the number of nodes in the tree WHILE you are iterating. You should keep track of it and then print it out to the screen. Do Not use the `size()` method for this.

    2. Print out the data while you are iterating.

2. Write a method `boolean allEven(Node root)` which takes in a node and returns `true` when all elements in the tree are even
and `false` otherwise.

3. Write a method `Integer findMinimum(Node root)` which takes in a node and
returns the minimum integer in a binary search tree of ints.

First look at the `TreeMap` and `TreeSet` class on the Oracle web site as always!

Look at All of the methods that you can use, as well as the other documentation.