Heap. Related to the [Stable Heap](https://github.com/airliti/estructura/wiki/Stable-Heap).

----

* [Heap vs. Stable Heap](#heap-vs-stable-heap)
* [Min Heap, Max Heap?](#min-heap-max-heap)

* [Require](#require)
* [Constructor](#constructor)
* [Operation](#operation)

----

### Heap vs. Stable Heap

A Stable Heap will attach an `insertNr` to each value you add by using the `.push()` method. When a value is compared against another value and if they are equal? Then the `insertNr` will be used to ensure a First In First Out mechanism.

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
    if (itemA.vehicleType === 'M' && itemB.vehicleType === 'C') return -1
    if (itemA.vehicleType === 'C' && itemB.vehicleType === 'M') return +1

    return 0
}

const aHeap = new Heap(customComparator) // new StableHeap(customComparator)

aHeap.push({vehicleType: 'M', aValue: '1th Motorcycle'})
aHeap.push({vehicleType: 'C', aValue: '1th Car'})
aHeap.push({vehicleType: 'M', aValue: '3th Motorcycle'})
aHeap.push({vehicleType: 'M', aValue: '4th Motorcycle'})
aHeap.push({vehicleType: 'C', aValue: '2th Car'})

aHeap.toArray().map(anObj => anObj.aValue).join(', ')
```

Heap

```
>>> "1th Motorcycle", "4th Motorcycle", "3th Motorcycle", "1th Car", "2th Car"
```

Stable Heap

```
>>> "1th Motorcycle", "3th Motorcycle", "4th Motorcycle", "1th Car", "2th Car"
```

### Min Heap, Max Heap?

By default a `Heap` is a `MinHeap`. The `MaxHeap` is essentially a reversed `MinHeap`. 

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

Or with a custom comparison `Function`.

```javascript
const customComparator = (itemA, itemB) => {
    // -1, +1, 0
}

const aHeap = new Heap(customComparator)
```

Or use the static `.from()` method with an `Iterable` as parameter.

```javascript
const aHeap = Heap.from(['A', 'B', 'C', 'D'])
```

It is also possible to provide a custom comparison `Function` with the `.from()` method.

```javascript
const customComparator = (itemA, itemB) => {
    // +1, -1, 0
}

const aHeap = Heap.from(['A', 'B', 'C', 'D'], customComparator)
```

### Operation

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