Double Linked List. Related to the [[Deque|Deque]].

```javascript
const DoubleLinkedList = require('estructura/double-linked-list')
```

### Constructor

```javascript
/**
 * @type {DoubleLinkedList}
 */
const doubleLinkedList = new DoubleLinkedList()
```

Or by using the static `.from()` method with an Iterable as parameter.

```javascript
/**
 * @type {DoubleLinkedList}
 */
const doubleLinkedList = DoubleLinkedList.from(['A', 'B', 'C', 'D'])
```

### Using the Double Linked List

* [#.size](#size)
* [#.push](#push)
* [#.unshift](#unshift)
* [#.pop](#pop)
* [#.shift](#shift)
* [#.concat](#concat)
* [#.toArray](#toarray)

#### #.size

```javascript
const doubleLinkedList = new DoubleLinkedList()

doubleLinkedList.size
>>> 0
```

#### #.push

`O(1)`

```javascript
const doubleLinkedList = new DoubleLinkedList()

doubleLinkedList.push('A')
```

#### #.unshift

`O(1)`

```javascript
const doubleLinkedList = new DoubleLinkedList()

doubleLinkedList.unshift('A')
```

#### #.shift

`O(1)`

```javascript
const doubleLinkedList = new DoubleLinkedList()
doubleLinkedList.push('A')
doubleLinkedList.push('B')

doubleLinkedList.shift()
>>> A
```

#### #.pop

`O(1)`

```javascript
const doubleLinkedList = new DoubleLinkedList()
doubleLinkedList.push('A')
doubleLinkedList.push('B')

doubleLinkedList.pop()
>>> B
```

#### #.concat

```javascript
const doubleLinkedList = new DoubleLinkedList()
doubleLinkedList.push('A')
doubleLinkedList.push('B')

const concatenatedDoubleLinkedList = doubleLinkedList.concat(['C', 'D'], ['E', 'F'])

concatenatedDoubleLinkedList.pop()
>>> F
```

#### #.toArray

```javascript
const doubleLinkedList = new DoubleLinkedList()
doubleLinkedList.push('A')
doubleLinkedList.push('B')

const toArray = doubleLinkedList.toArray()

toArray[0]
>>> A
```