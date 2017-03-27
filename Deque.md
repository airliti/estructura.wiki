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

<sup>The maximum of `O(n / 2)` is due to the resizing of the Array used for the Double-Ended Queue. If you would have a Deque with a size of 10 by using `.push()`, if you then used the `.shift()` method 5x it will slice the Array used in half. Otherwise it will just set the first item to be shifted to `null` and return the associated value.</sup>

```javascript
const aDeque = new Deque()
aDeque.push('A')
aDeque.push('B')

aDeque.shift()
>>> A
```

#.pop

Maximum of `O(n / 2)`

<sup>See the #.shift method for more information about to why there is a `O(n / 2)`.</sup>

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