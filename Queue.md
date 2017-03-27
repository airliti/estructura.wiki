Queue.

```javascript
const Queue = require('estructura/queue')
```

* [Creating a new Queue](#constructor)
* [Using the Queue](#using-the-queue)
* [Performance](#performance)

### Constructor

```javascript
const aQueue = new Queue()
```

Alternatively, use the `.from()` method with an Iterable as parameter.

```javascript
const aQueue = Queue.from(['A', 'B', 'C', 'D'])
```

### Using the Queue

* [#.size](#size)
* [#.enqueue](#enqueue)
* [#.dequeue](#dequeue)
* [#.peek](#peek)
* [#.toArray](#toarray)

#### #.size

```javascript
const aQueue = new Queue()

aQueue.size
>>> 0
```

#### #.enqueue

```javascript
const aQueue = new Queue()

aQueue.enqueue('A')
```

#### #.dequeue

```javascript
const aQueue = new Queue()
aQueue.enqueue('A')
aQueue.enqueue('B')

aQueue.dequeue()
>>> A
```

#### #.peek

Retrieve the first item within the Queue without removing it.

```javascript
const aQueue = new Queue()
aQueue.enqueue('A')
aQueue.enqueue('B')

aQueue.peek()
>>> A
```

#### #.toArray

```javascript
const aQueue = new Queue()
aQueue.enqueue('A')
aQueue.enqueue('B')

const toArray = aQueue.toArray()

toArray[0]
>>> A
```

### Performance

Soon.