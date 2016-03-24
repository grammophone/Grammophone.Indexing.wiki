This .NET library offers:
* Generalized edit distance functionality, for any primitive or object in place of characters, using generalized distance funtions.
* Various forms of a generalized radix tree. The trees are generalized in the sense that they uses any type as a character, and they can contain more than one items along with optional user-defined extra data per item stored. Items will be mentioned as 'words' hereon.
* Combination of the above to offer approximate search.
* Implementation of the "all-substrings" kernel, see below.

The concrete implementations of the trees spawn from a common abstract ancestor, the `RadixTree`. The following UML diagram summarizes the class hierarchy of the trees.

![Trees class diagram](http://s11.postimg.org/xgfhyajab/Indexing_Class_Diagram.png)