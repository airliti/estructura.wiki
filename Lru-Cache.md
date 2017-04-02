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

* [#.get](#get)
* [#.set](#set)
* [#.has](#has)
* [#.delete](#delete)
* [#.prune](#prune)

**Note**: the use of a `Function` or `Object` as an unique identifier is supported.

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

lruCache.delete('Key-01')
```

#### #.prune

`O(n)`

Go over each item and check whether the `maxAge` has surpassed.

```javascript
const lruCache = new LruCache()

lruCache.prune()
```