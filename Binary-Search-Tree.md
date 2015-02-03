> In computer science, a binary search tree (BST), sometimes also called an ordered or sorted binary tree, is a node-based binary tree data structure where each node has a comparable key (and an associated value) and satisfies the restriction that the key in any node is larger than the keys in all nodes in that node's left subtree and smaller than the keys in all nodes in that node's right sub-tree. Each node has no more than two child nodes. Each child must either be a leaf node or the root of another binary search tree. The left sub-tree contains only nodes with keys less than the parent node; the right sub-tree contains only nodes with keys greater than the parent node. BSTs are also dynamic data structures, and the size of a BST is only limited by the amount of free memory in the operating system. The main advantage of binary search trees is that it remains ordered, which provides quicker search times than many other data structures.

_<p align="right">Wikipedia</p>_

```JavaScript
var tree = new BSTree(); //an empty tree
```

## Methods

### getIterator()
This method returns an iterator for scanning the tree. The iterator is useful in order to get a full decoupling in your classes. This avoid, to the class that uses the iterator, to know what type of data structure stores the data.
```JavaScript
var tree = new BSTree();
var it = tree.getIterator();
for(it.first(); !it.isDone(); it.next()) {
  var item = it.getItem();
  //do something
}
```
The iterator starts from the most left item of the tree.
#### Complexity: _O_(1)

### insert(key, item)
This method insert the item into the tree. The item could be whatever you want.
```JavaScript
var tree = new BSTree();
tree.insert(0, 8); //tree contains 8
tree.insert(1, 2); //tree contains 8, 2
```
#### Complexity: _O_(log _n_)

### search(key, node)
This method search the item relatives to the key in the tree. The search could start from a desired node of the tree but this parameter could be omitted. The search returns undefined if the key there isn't in the tree.
```JavaScript
var tree = new BSTree();
tree.insert(0, 8); //tree contains 8
tree.insert(1, 2); //tree contains 8, 2
tree.search(0); //8
tree.search(0, tree.maximum()); //undefined
```
#### Complexity: _O_(log _n_)

### minimum(node)
This method returns the node relatives to the minimum key of the tree. The parameter node is optional, but it's necessary if you desire the minimum key of the tree represented by the node as root.
```JavaScript
var tree = new BSTree();
tree.insert(0, 8); //tree contains 8
tree.insert(1, 2); //tree contains 8, 2
tree.minimum(); //8
tree.minimum(tree.maximum()); //2
```
#### Complexity: _O_(log _n_)

### maximum(node)
This method returns the node relatives to the maximum key of the tree. The parameter node is optional, but it's necessary if you desire the maximum key of the tree represented by the node as root.
```JavaScript
var tree = new BSTree();
tree.insert(0, 8); //tree contains 8
tree.insert(1, 2); //tree contains 8, 2
tree.maximum(); //2
tree.maximum(tree.minimum()); //8
```
#### Complexity: _O_(log _n_)

### successor(node)
This method returns the node that's the successor in the tree. If the node correspond with the maximum, null will be returned.
```JavaScript
var tree = new BSTree();
tree.insert(0, 8); //tree contains 8
tree.insert(1, 2); //tree contains 8, 2
tree.successor(tree.minimum()); //2
tree.successor(tree.maximum()); //null
```
#### Complexity: _O_(log _n_)

### predecessor(node)
This method returns the node that's the predecessor in the tree. If the node correspond with the minimum, null will be returned.
```JavaScript
var tree = new BSTree();
tree.insert(0, 8); //tree contains 8
tree.insert(1, 2); //tree contains 8, 2
tree.successor(tree.maximum()); //8
tree.successor(tree.minimum()); //null
```
#### Complexity: _O_(log _n_)

### deleteNode(node)
This method delete the node from the tree.
```JavaScript
var tree = new BSTree();
tree.insert(0, 8); //tree contains 8
tree.insert(1, 2); //tree contains 8, 2
tree.deleteNode(tree.maximum()); //tree contains 2
```
#### Complexity: _O_(log _n_)