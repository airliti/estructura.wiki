Queue.

----

* [Require](#require)

* [Constructor](#constructor)

* [Operation](#operation)

* [Performance](#performance)

----

### Require

```javascript
const Queue = require('estructura/queue')
```

### Constructor

```javascript
const aQueue = new Queue()
```

Alternatively, use the `.from()` method with an `Iterable` as parameter.

```javascript
const aQueue = Queue.from(['A', 'B', 'C', 'D'])
```

### Operation

* [#.size](#size)
* [#.enqueue](#enqueue)
* [#.dequeue](#dequeue)
* [#.peek](#peek)
* [#.peekFront](#peekfront)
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

Alias: `#.peekFront`

#### #.peekFront

`@see #.peek`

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

Dependent on your use case, the [Double Linked List](https://github.com/airliti/estructura/wiki/Double-Linked-List) may be a good alternative for the Queue. Use `.push()` and `.shift()` instead of `.enqueue()` and `.dequeue()`. However, normally the Queue should yield a better performance. And for small Queues a normal Array could do the trick.