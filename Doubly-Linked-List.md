Doubly Linked List. Related to the [[Deque|Deque]].

----

* [Require](#require)

* [Constructor](#constructor)

* [Operation](#operation)

----

### Require

```javascript
const DoublyLinkedList = require('estructura/doubly-linked-list')
```

### Constructor

```javascript
const doublyLinkedList = new DoublyLinkedList()
```

Or by using the static `.from()` method with an `Iterable` as parameter.

```javascript
const doublyLinkedList = DoublyLinkedList.from(['A', 'B', 'C', 'D'])
```

### Operation

* [#.size](#size)
* [#.push](#push)
* [#.unshift](#unshift)
* [#.pop](#pop)
* [#.shift](#shift)
* [#.peek](#peek)
* [#.peekFront](#peekfront)
* [#.peekBack](#peekback)
* [#.toArray](#toarray)

#### #.size

```javascript
const doublyLinkedList = new DoublyLinkedList()

doublyLinkedList.size
>>> 0
```

#### #.push

`O(1)`

```javascript
const doublyLinkedList = new DoublyLinkedList()

doublyLinkedList.push('A')
```

#### #.unshift

`O(1)`

```javascript
const doublyLinkedList = new DoublyLinkedList()

doublyLinkedList.unshift('A')
```

#### #.shift

`O(1)`

```javascript
const doublyLinkedList = new DoublyLinkedList()
doublyLinkedList.push('A')
doublyLinkedList.push('B')

doublyLinkedList.shift()
>>> A
```

#### #.pop

`O(1)`

```javascript
const doublyLinkedList = new DoublyLinkedList()
doublyLinkedList.push('A')
doublyLinkedList.push('B')

doublyLinkedList.pop()
>>> B
```

#### #.peek

`O(1)`

```javascript
const doublyLinkedList = new DoublyLinkedList()
doublyLinkedList.push('A')
doublyLinkedList.push('B')

doublyLinkedList.peek()
>>> A
```

Alias: `#.peekFront`

#### #.peekFront

`@see #.peek`

#### #.peekBack

Will return the last item within a Doubly Linked List. If only 1 item is present, then the `.peekBack()` method will become an alias for `.peek()`.

`O(1)`

```javascript
const doublyLinkedList = new DoublyLinkedList()
doublyLinkedList.push('A')
doublyLinkedList.push('B')

doublyLinkedList.peekBack()
>>> B
```

#### #.toArray

```javascript
const doublyLinkedList = new DoublyLinkedList()
doublyLinkedList.push('A')
doublyLinkedList.push('B')

const toArray = doublyLinkedList.toArray()

toArray[0]
>>> A
```