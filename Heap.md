Heap. Related to the [Stable Heap](https://github.com/airliti/estructura/wiki/Stable-Heap).

----

* [Heap vs. Stable Heap](#heap-vs-stable-heap)
* [Min Heap, Max Heap?](#min-heap-max-heap)

* [Require](#require)
* [Constructor](#constructor)
* [Using the Heap](#using-the-heap)

----

### Heap vs. Stable Heap

**Example:** If you went on vacation on a motorcycle and arrived at a toll booth, it would be awesome that you get prioritized in favor of the car queue.

```javascript
/**
 * Sort based on the .vehicleType value.
 *
 * @param itemA
 * @param itemB
 *
 * @return {Number}
 */
const customComparator = function (itemA, itemB) {
    if (itemA.vehicleType === 'MOTORCYCLE' && itemB.vehicleType === 'CAR') return -1
    if (itemA.vehicleType === 'CAR' && itemB.vehicleType === 'MOTORCYCLE') return +1

    return 0
}
```

Now we have a Comparator Function that is going to prioritize the motorcycle queue. However, if within that queue the time of arrival is important, then you should definitely use the `StableHeap`. In the other case, the normal `Heap` will do fine. 

```javascript
const aHeap = new Heap(customComparator) // new StableHeap(customComparator)

aHeap.push({vehicleType: 'MOTORCYCLE', aValue: '1th, a Motorcycle'})
aHeap.push({vehicleType: 'CAR', aValue: '2th, a Car'})
aHeap.push({vehicleType: 'MOTORCYCLE', aValue: '3th, a Motorcycle'})
aHeap.push({vehicleType: 'MOTORCYCLE', aValue: '4th, a Motorcycle'})

aHeap.toArray().map(anObj => anObj.aValue).join(', ')
```

Heap

```
>>> "1th, a Motorcycle", "4th, a Motorcycle", "3th, a Motorcycle", "2th, a Car"
```

Stable Heap

```
>>> "1th, a Motorcycle", "3th, a Motorcycle", "4th, a Motorcycle", "2th, a Car"
```

### Min Heap, Max Heap?

By default a `Heap` is a `MinHeap` and the `MaxHeap` is a `Heap` where we swap `itemA` and `itemB` when using the Comparator Function.

### Require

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