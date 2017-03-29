Double Linked List. Related to the [[Deque|Deque]].

----

* [Require](#require)

* [Constructor](#constructor)

* [Operation](#operation)

----

### Require

```javascript
const DoubleLinkedList = require('estructura/double-linked-list')
```

### Constructor

```javascript
const doubleLinkedList = new DoubleLinkedList()
```

Or by using the static `.from()` method with an `Iterable` as parameter.

```javascript
const doubleLinkedList = DoubleLinkedList.from(['A', 'B', 'C', 'D'])
```

### Operation

* [#.size](#size)
* [#.push](#push)
* [#.unshift](#unshift)
* [#.pop](#pop)
* [#.shift](#shift)
* [#.peek](#peek)
* [#.peekBack](#peekback)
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

#### #.peek

`O(1)`

```javascript
const doubleLinkedList = new DoubleLinkedList()
doubleLinkedList.push('A')
doubleLinkedList.push('B')

doubleLinkedList.peek()
>>> A
```

#### #.peekBack

Will return the last item within a Double Linked List. If only 1 item is present, then the `.peekBack()` method will become an alias for `.peek()`.

`O(1)`

```javascript
const doubleLinkedList = new DoubleLinkedList()
doubleLinkedList.push('A')
doubleLinkedList.push('B')

doubleLinkedList.peekBack()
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