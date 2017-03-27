## Deque

Double-Ended Queue.

```javascript
const Deque = require('estructura/deque')
```

### Constructor

```javascript
/**
 * @type {Deque}
 */
const aDeque = new Deque()
```

Or by using the static `.from()` method. Use an Iterable as parameter.

```javascript
/**
 * @type {Deque}
 */
const aDeque = Deque.from(['A', 'B', 'C', 'D'])
```

### Operation

#.size

```javascript
const aDeque = new Deque()

aDeque.size
>>> 0
```

#.push

`O(1)`

```javascript
const aDeque = new Deque()

aDeque.push('A')
```

#.unshift

`O(1)`

```javascript
const aDeque = new Deque()

aDeque.unshift('A')
```

#.shift

Maximum of `O(n / 2)`

```javascript
const aDeque = new Deque()
aDeque.push('A')
aDeque.push('B')

aDeque.shift()
>>> A
```

#.pop

Maximum of `O(n / 2)`

```javascript
const aDeque = new Deque()
aDeque.push('A')
aDeque.push('B')

aDeque.pop()
>>> B
```

#.concat

...

### Performance

Dependent on your Use Case, either the Deque or the Double Linked List will be faster.