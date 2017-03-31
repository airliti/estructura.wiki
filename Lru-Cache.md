Lease Recently Used Cache.

----

* [Require](#require)

* [Constructor](#constructor)

* [Operation](#operation)

----

### Require

```javascript
const LruCache = require('estructura/lru-cache')
```

### Constructor

```javascript
/**
 * @constructor
 * 
 * @param {Number} maxSize
 * @param {Number} maxAge
 *    Infinity by default. Or use a number specifying the maximum age in Milliseconds.
 */
const lruCache = new LruCache(maxSize: Number, maxAge: Number)
```

### Operation

* [#.size](#size)
* [#.set](#set)
* [#.has](#has)
* [#.get](#get)
* [#.delete](#delete)

#### #.size

```javascript
const lruCache = new LruCache()

lruCache.size
>>> 0
```

#### #.set

`O(1)`

```javascript
const lruCache = new LruCache()

lruCache.set('A', 'I am A.')
```

#### #.has

`O(1)`

Check whether a specific key is defined within the Cache.

```javascript
const lruCache = new LruCache()
lruCache.set('A', 'I am A.')

lruCache.has('A')
>>> true
```

#### #.get

`O(1)`

```javascript
const lruCache = new LruCache()
lruCache.set('A', 'I am A.')

aDeque.get('A')
>>> I am A.
```

#### #.delete

`O(1)`

```javascript
const lruCache = new LruCache()
lruCache.set('A', 'I am A.')

aDeque.delete('A')
```