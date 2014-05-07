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
var it = list.getIterator();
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
#### Complexity: _O_(1)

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

### popBack()
This method remove the item at the tail of the list. The item is returned.
```JavaScript
var list = new DoubleLinkedList(4, 2); //list contains 4, 2
list.popBack(); //2 and list contains 4
```
#### Complexity: _O_(1)

### multiPopFront(times)
This method removes the first times items at the head of the list. The items are returned as an array.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2); //list contains 6, 8, 4, 2
list.multiPopFront(2); //[6, 8] and list contains 4, 2
```
#### Complexity: _O_(n)

### multiPopBack(times)
This method removes the last times items at the tail of the list. The items are returned as an array.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2); //list contains 6, 8, 4, 2
list.multiPopBack(2); //[2, 4] and list contains 6, 8
```
#### Complexity: _O_(n)

### peek()
This method takes the item at the head of the list without removing it.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2); //list contains 6, 8, 4, 2
list .peek(); //6 and list contains 6, 8, 4, 2
```
#### Complexity: _O_(1)

### addAt(index, item)
This method add the item at the position index of the list. The item could be whatever you want.
If the index is lower than 0, the item won't be added. Instead, if the index is over the length of the list, will be added empty nodes until the position will reached.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2);
list.addAt(2, 9); //list contains 6, 8, 9, 4, 2
list.addAt(-1, 5); //list contains 6, 8, 9, 4, 2
list.addAt(7, 1); //list contains 6, 8, 9, 4, 2, empty, empty, 1
```
#### Complexity: _O_(n)

### removeAt(index)
This method removes the item stored at the position index of the list. The item is not returned.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2, 7); //list contains 6, 8, 4, 2, 7
list.removeAt(1); //list contains 6, 4, 2, 7
list.removeAt(2); //list contains 6, 4, 7
```
#### Complexity: _O_(n)

### remove(item, callback)
This method removes the first item that satisfy the condition represented by the callback function. The item is not returned. The callback could be omitted. In this case the method checks if the item there is in the list.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2);
list.remove(8); //list contains 6, 4, 2
```
If you desire a more complex research of an item you need to pass also the callback parameter. The callback must accept the item the iteration is working on. In that case the item parameter could be omitted because it won't be used to evaluate the condition.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2);
var callback = function(item) { //this function checks if there is a number lower than 5.
  return item < 5;
};
list.remove(null, callback); //list contains 6, 8, 2
```
In this example we deal with more complex items.
```JavaScript
var itemA = {parent: null; key: 0};
var itemB = {parent: itemA; key: 1};
var list = new DoubleLinkedList(itemA, itemB);
var callback = function(item) { //this function checks if there is an item whose parent is itemA 
  return item.parent === itemA;
};
list.remove(null, callback); //list contains itemA
```
#### Complexity: _O_(n)

### removeAll(item, callback)
This method removes all the items that satisfy the condition represented by the callback function. The items are not returned. The callback could be omitted. In this case the method checks if the item there is in the list.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 8, 2);
list.removeAll(8); //list contains 6, 4, 2
```
If you desire a more complex research of an item you need to pass also the callback parameter. The callback must accept the item the iteration is working on. In that case the item parameter could be omitted because it won't be used to evaluate the condition.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2);
var callback = function(item) { //this function checks if there is a number lower than 5.
  return item < 5;
};
list.removeAll(null, callback); //list contains 6, 8
```
In this example we deal with more complex items.
```JavaScript
var itemA = {parent: null; key: 0};
var itemB = {parent: itemA; key: 1};
var itemC = {parent: itemA; key: 2};
var list = new DoubleLinkedList(itemA, itemB, itemC);
var callback = function(item) { //this function checks if there is an item whose parent is itemA 
  return item.parent === itemA;
};
list.removeAll(null, callback); //list contains itemA
```
#### Complexity: _O_(n)

### removeSegment(from, to)
This method removes the item stored from the position from to the position to of the list. The items are returned.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2, 7);
list.removeSegment(1, 3); //[8, 4, 2] and list contains 6, 7
```
#### Complexity: _O_(n)

### modifyAt(index, item)
This method modifies the item stored at the position index of the list.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2, 7);
list.modifyAt(1, 6); //list contains 6, 6, 4, 2, 7
```
#### Complexity: _O_(n)

### clear()
This method empty the list.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2);
list.clear(); //the list is empty
```
#### Complexity: _O_(1)

### contains(item, callback)
This method checks if the list contains an item that satisfy the condition represented by the callback function. The callback could be omitted. In this case the method checks if the item is simply contained in the list.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2);
list.contains(4); //true
list.contains(1); //false
```
If you desire a more complex research of an item you need to pass also the callback parameter. The callback must accept the item the iteration is working on. In that case the item parameter could be omitted because it won't be used to evaluate the condition.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2);
var callback = function(item) { //this function checks if there is a number lower than 5.
  return item < 5;
};
list.contains(null, callback); //true
```
In this example we deal with more complex items.
```JavaScript
var itemA = {parent: null; key: 0};
var itemB = {parent: itemA; key: 1};
var list = new DoubleLinkedList(itemA, itemB);
var callback = function(item) { //this function checks if there is an item whose parent is itemA 
  return item.parent === itemA;
};
list.contains(null, callback); //true
```
#### Complexity: _O_(n)

### execute(callback)
This method execute the callback function for each item stored in the list. The callback must accept the item the iteration is working on. The callback must also return a value to assign to the item.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2);
var callback = function(item) { //this function returns the square for each item
  return item * item;
};
list.execute(callback); //list contains 36, 64, 16, 4
```
In this example we deal with more complex items.
```JavaScript
var list = new DoubleLinkedList(0, 1);
var callback = function(item) { //this function encapsulate each item into an object
  return {x: item, y: item + 2};
};
list.execute(callback); //list contains {x: 0, y: 2}, {x: 1, y: 3}
```
#### Complexity: _O_(n)

### getNode(index)
This method returns the node at position index of the list.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2);
list.getNode(0); //{item: 0, next: node}
list.getNode(1); //{item: 1, next: node}
```
#### Complexity: _O_(n)

### getItem(index)
This method returns the item at position index of the list.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2);
list.getItem(0); //6
list.getItem(1); //8
```
#### Complexity: _O_(n)

### toArray()
This method returns an array that contains the items of the list.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2);
list.toArray(); //[6, 8, 4, 2]
```
#### Complexity: _O_(n)

### fromArray(array)
This method fill the list from the array.
```JavaScript
var list = new DoubleLinkedList();
list.fromArray([6, 8, 4, 2]); //list contains 6, 8, 4, 2
```
#### Complexity: _O_(n)

### getLength()
This method returns the length of the list so the number of items stored.
```JavaScript
var list = new DoubleLinkedList();
list.getLength() //0 - the list is empty
list.pushBack(0);
list.pushBack(1);
list.pushBack(2);
list.getLength(); //3
```
#### Complexity: _O_(1)

### isEmpty()
This method checks if the list is empty or not.
```JavaScript
var list = new DoubleLinkedList();
list.isEmpty(); //true
list.pushBack(6);
list.pushBack(8);
list.pushBack(2);
list.isEmpty(); //false
```
#### Complexity: _O_(1)

### filter(callback)
This method returns all the items that satisfies the condition represented by the callback. The callback must accept the item the iteration is working on.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2);
var callback = function(item) { //this function checks if the item is lower than 4 or greater than 6
  return item < 4 || item > 6;
};
list.filter(callback); //[2, 8];
```
In this example we deal with more complex items.
```JavaScript
var itemA = {parent: null, item: 0};
var itemB = {parent: itemA, item: 1};
var itemC = {parent: itemB, item: 2};
var itemD = {parent: null, item: 3};
var list = new DoubleLinkedList(itemA, itemB, itemC, itemD);
var callback = function(item) { //this function checks if itemA is in the same hierarchy of the item
  while(item.parent || item === itemA)
    item = item.parent;
  return item === itemA;
};
list.filter(callback); //[itemC, itemB, itemA]
```
#### Complexity: _O_(n)

### indexOf(item, callback)
This method returns the first position of the item that satisfy the condition represented by the callback function. The callback could be omitted. In this case the method returns the first position where the item is stored. If nothing has been found, the method returns -1.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2);
list.indexOf(4); //2
list.indexOf(5); //-1
```
If you desire a more complex research of an item you need to pass also the callback parameter. The callback must accept the item the iteration is working on. In that case the item parameter could be omitted because it won't be used to evaluate the condition.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2);
var callback = function(item) { //this function checks if there is a number lower than 5.
  return item < 5;
};
list.indexOf(null, callback); //2
```
In this example we deal with more complex items.
```JavaScript
var itemA = {parent: null; key: 0};
var itemB = {parent: itemA; key: 1};
var list = new DoubleLinkedList(itemA, itemB);
var callback = function(item) { //this function checks if there is an item whose parent is itemA 
  return item.parent === itemA;
};
list.indexOf(null, callback); //1
```
#### Complexity: _O_(n)

### lastIndexOf(item, callback)
This method returns the last position of the item that satisfy the condition represented by the callback function. The callback could be omitted. In this case the method returns the last position where the item is stored. If nothing has been found, the method returns -1.
```JavaScript
var list = new DoubleLinkedList(6, 2, 4, 8, 6, 8, 4, 2);
list.lastIndexOf(4); //6
list.lastIndexOf(5); //-1
```
If you desire a more complex research of an item you need to pass also the callback parameter. The callback must accept the item the iteration is working on. In that case the item parameter could be omitted because it won't be used to evaluate the condition.
```JavaScript
var list = new DoubleLinkedList(6, 2, 4, 8, 6, 8, 4, 2);
var callback = function(item) { //this function checks if there is a number lower than 5.
  return item < 5;
};
list.lastIndexOf(null, callback); //4
```
In this example we deal with more complex items.
```JavaScript
var itemA = {parent: null; key: 0};
var itemB = {parent: itemA; key: 1};
var list = new DoubleLinkedList(itemA, itemB, itemB);
var callback = function(item) { //this function checks if there is an item whose parent is itemA 
  return item.parent === itemA;
};
list.lastIndexOf(null, callback); //2
```
#### Complexity: _O_(n)

### allIndexedOf(item, callback)
This method returns all the positions of the items that satisfy the condition represented by the callback function. The callback could be omitted. In this case the method returns all the positions where the item is stored.
```JavaScript
var list = new DoubleLinkedList(6, 2, 4, 8, 6, 8, 4, 2);
list.allIndexesOf(4); //[2, 6]
list.allIndexesOf(5); //[]
```
If you desire a more complex research of an item you need to pass also the callback parameter. The callback must accept the item the iteration is working on. In that case the item parameter could be omitted because it won't be used to evaluate the condition.
```JavaScript
var list = new DoubleLinkedList(6, 2, 4, 8, 6, 8, 4, 2);
var callback = function(item) { //this function checks if there is a number lower than 5.
  return item < 5;
};
list.allIndexesOf(null, callback); //[1, 2, 6, 7]
```
In this example we deal with more complex items.
```JavaScript
var itemA = {parent: null; key: 0};
var itemB = {parent: itemA; key: 1};
var list = new DoubleLinkedList(itemA, itemB, itemB);
var callback = function(item) { //this function checks if there is an item whose parent is itemA 
  return item.parent === itemA;
};
list.allIndexesOf(null, callback); //[1, 2]
```
#### Complexity: _O_(n)

### parallelSort()
This method sorts the list taking advantage of the workers of JavaScript. Unfortunately, it's very instable due to the various implementation of that in different browsers. In particular there's a maximum number of worker that could be active and for many browser this number is very low causing the crash of the page. So it's dissuaded from a serious use but this is one of the possible use of the JavaScript's workers. If you are interested in, you could read the code to understand how it works. In this case, the use of the workers is more similar than an [actor](http://en.wikipedia.org/wiki/Actor_model) rather than a common [thread](http://en.wikipedia.org/wiki/Thread_(computing)).
```JavaScript
var list = new DoubleLinkedList(6, 3, 2, 7, 4, 8);
list.parallelSort(); //list contains 2, 3, 4, 6, 7, 8
```
#### Complexity: _O_(_n_log_n_)

### sort(callback)
This method sorts the list using the callback in order to get the right element to compare. The callback could be omitted.
```JavaScript
var list = new DoubleLinkedList(6, 3, 2, 7, 4, 8);
list.sort(); //list contains 2, 3, 4, 6, 7, 8
```
If you desire a more complex research of an item you need to pass also the callback parameter. The callback must accept the item the iteration is working on.
```JavaScript
var list = new DoubleLinkedList(6, 2, 4, 8, 6, 8, 4, 2);
var callback = function(item) { //this function return the opposite item
  return -item;
};
list.sort(callback); //list contains 8, 7, 6, 4, 3, 2
```
In this example we deal with more complex items.
```JavaScript
var itemA = {parent: null; key: 0};
var itemB = {parent: itemA; key: 1};
var list = new DoubleLinkedList(itemA, itemB, itemB);
var callback = function(item) { //this function return the key of the item
  return item.key;
};
list.sort(callback); //list contains itemB, itemB, itemA
```
#### Complexity: _O_(_n_log_n_)

### reverse()
This method reverses the items stored in the list
```JavaScript
var list = new DoubleLinkedList(6, 3, 2, 7, 4, 8);
list.reverse(); //list contains 8, 4, 7, 2, 3, 6
```
#### Complexity: _O_(n)

### count(callback)
This method returns the number of the items that satisfy the condition represented by the callback function.
```JavaScript
var list = new DoubleLinkedList(6, 2, 4, 8, 6, 8, 4, 2);
var callback = function(item) { //this function checks if there is a number lower than 5.
  return item < 5;
};
list.count(callback); //4
```
In this example we deal with more complex items.
```JavaScript
var itemA = {parent: null; key: 0};
var itemB = {parent: itemA; key: 1};
var list = new DoubleLinkedList(itemA, itemB, itemB);
var callback = function(item) { //this function checks if there is an item whose parent is itemA 
  return item.parent === itemA;
};
list.count(callback); //2
```
#### Complexity: _O_(n)

### join(list)
This method append the list at the end of this list.
```JavaScript
var listA = new DoubleLinkedList(6, 8, 4, 2);
var listB = new DoubleLinkedList(7, 8, 5, 3);
listA.join(listB); //listA contains 6, 8, 4, 2, 7, 8, 5, 3
```
#### Complexity: _O_(1)

### divide(index)
This method divides the list at the position index and return a list containing the items cut from the list.
```JavaScript
var listA = new DoubleLinkedList(6, 8, 4, 2);
var listB = listA.divide(2); //listB contains 4, 2 and listA contains 6, 8
```
#### Complexity: _O_(n)

### split(size)
This method divides the list into an array of lists each one of a maximum length equals to the parameter size. 
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2, 5, 7, 9, 1);
var lists = list.split(3); //lists contains 3 lists
lists[0]; //contains 6, 8, 4
lists[1]; //contains 2, 5, 7
lists[2]; //contains 9, 1
```
#### Complexity: _O_(n)

### clone()
This method returns a clone of the list. The items are cloned only if there's a method _clone()_ to invoke, otherwise they will be shared with the old list. This problem there is not if items are not object.
```JavaScript
var list = new DoubleLinkedList(6, 8, 4, 2);
var clone = list.clone(); //clone contains 6, 8, 4, 2
```
#### Complexity: _O_(n)

### cloneDistinct()
This method returns a clone of the list containing only one copy of the same item. The items are cloned only if there's a method _cloneDistinct()_ to invoke or at least a method _clone()_, otherwise they will be shared with the old list. This problem there is not if items are not object.
```JavaScript
var list = new DoubleLinkedList(2, 8, 4, 6, 8, 4, 2, 6);
var clone = list.cloneDistinct(); //clone contains 2, 8, 4, 6
```
#### Complexity: _O_(n·m)
m: the number of distinct elements stored in the list.
The time required depends strongly from the number of items duplicated. If the number of items duplicated is very high, then m tend to be near 1 (when the list contains only one distinct item) so complexity will be _O_(n). If the number of items duplicated is very low, then m tend to be near n (when the list doesn't contain any duplicated items) so complexity will be _O_(n<sup>2</sup>).