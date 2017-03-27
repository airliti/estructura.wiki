Heap. Related to the [Stable Heap](https://github.com/airliti/estructura/wiki/Stable-Heap). If you need a Heap that is tracking the insertion order, please use the Stable Heap.

```javascript
const Heap = require('estructura/heap')

const MinHeap = require('estructura/heap').MinHeap
const MaxHeap = require('estructura/heap').MaxHeap
```

### Constructor

```javascript
const aHeap = new Heap()
```

Or use the static `.from()` method with an Iterable as parameter.

```javascript
const aHeap = Heap.from(['A', 'B', 'C', 'D'])
```

### Using the Heap

* [#.size](#size)
* [#.push](#push)
* [#.pop](#pop)
* [#.concat](#concat)
* [#.toArray](#toarray)

#### #.size

```javascript
const aHeap = new Heap()

aHeap.size
>>> 0
```

#### #.push

`O(1)`

```javascript
const aHeap = new Heap()

doubleLinkedList.push('A')
```

#### #.pop

`O(1)`

```javascript
const aHeap = new Heap()
aHeap.push('A')
aHeap.push('B')

aHeap.pop()
>>> A
```

#### #.concat

```javascript
const aHeap = new Heap()
aHeap.push('A')
aHeap.push('B')

const concatenatedHeap = aHeap.concat(['C', 'D'], ['E', 'F'])

concatenatedHeap.pop()
>>> A
```

#### #.toArray

```javascript
const aHeap = new Heap()
aHeap.push('A')
aHeap.push('B')

const toArray = aHeap.toArray()

toArray[0]
>>> A
```