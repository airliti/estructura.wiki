Least Recently Used Cache.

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
 * @param {Number} maxAge Milliseconds. By default set to Infinity.
 */
const lruCache = new LruCache(maxSize: Number, maxAge: Number)
```

### Operation

* [#.size](#size)
* [#.get](#get)
* [#.set](#set)
* [#.has](#has)
* [#.delete](#delete)

#### #.size

```javascript
const lruCache = new LruCache()

lruCache.size
>>> 0
```

#### #.get

`O(1)`

```javascript
const lruCache = new LruCache()
lruCache.set('A', 'I am A.')

aDeque.get('A')
>>> I am A.
```

#### #.set

`O(1)`

```javascript
const lruCache = new LruCache()

lruCache.set('A', 'I am A.')
```

#### #.has

`O(1)`

```javascript
const lruCache = new LruCache()
lruCache.set('A', 'I am A.')

lruCache.has('A')
>>> true
```

#### #.delete

`O(1)`

```javascript
const lruCache = new LruCache()
lruCache.set('A', 'I am A.')

aDeque.delete('A')
```