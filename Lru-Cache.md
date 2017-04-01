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
 * @param {Number} maxSize Is equal to Infinity, if not changed.
 * @param {Number} maxAge Milliseconds. By default set to Infinity.
 */
const lruCache = new LruCache(maxSize: Number, maxAge: Number)
```

### Operation

**Note**: the usage of an `Function` or `Object` as an unique identifier is supported.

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
lruCache.set('Key-01', 'I am A.')

lruCache.get('Key-01')
>>> I am A.
```

#### #.set

`O(1)`

```javascript
const lruCache = new LruCache()

lruCache.set('Key-01', 'I am A.')
```

#### #.has

`O(1)`

```javascript
const lruCache = new LruCache()
lruCache.set('Key-01', 'I am A.')

lruCache.has('Key-01')
>>> true
```

#### #.delete

`O(1)`

```javascript
const lruCache = new LruCache()
lruCache.set('Key-01', 'I am A.')

aDeque.delete('Key-01')
```