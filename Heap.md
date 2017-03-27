Heap. Related to the [Stable Heap](https://github.com/airliti/estructura/wiki/Stable-Heap).

* [Difference between a Heap and a Stable Heap](#difference-between-a-heap-and-a-stable-heap)
* [Creating a Heap](#constructor)
* [Using the Heap](#using-the-heap)

```javascript
const Heap = require('estructura/heap')

const MinHeap = require('estructura/heap').MinHeap
const MaxHeap = require('estructura/heap').MaxHeap
```

### Difference between a Heap and a Stable Heap

3 queues. A car, truck and motorcycle queue. If the order within each queue does NOT matter, then the Heap will do fine. In the other case you should use the Stable Heap.

```javascript
/**
 * Sort based on the .aPriority value.
 *
 * @param itemA
 * @param itemB
 *
 * @return {Number}
 */
const customComparator = function (itemA, itemB) {
    if (itemA.aPriority > itemB.aPriority) return +1
    if (itemA.aPriority < itemB.aPriority) return -1

    return 0
}

const aHeap = new Heap(customComparator)

aHeap.push({aPriority: 0, aValue: 'High! Pushed 1th'})
aHeap.push({aPriority: 2, aValue: 'Low.. Pushed 2th, I should be at the end.'})
aHeap.push({aPriority: 0, aValue: 'High! Pushed 3th'})
aHeap.push({aPriority: 0, aValue: 'High! Pushed 4th'})

aHeap.toArray().map(anObj => anObj.aValue).join(', ')
>>> "High! Pushed 1th", "High! Pushed 4th", "High! Pushed 3th", "Low.. Pushed 2th, I should be at the end."
```

The Stable Heap on the other hand would output `"High! Pushed 1th", "High! Pushed 3th", "High! Pushed 4th", "Low.. Pushed 2th, I should be at the end."`.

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