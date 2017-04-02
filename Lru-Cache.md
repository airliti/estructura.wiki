Least Recently Used Cache.

----

* [Introduction](#introduction)

* [Require](#require)

* [Constructor](#constructor)

* [Operation](#operation)

----

### Introduction

To keep the `LruCache` as performant as possible, a trade-off has been implemented to do so. The removal / deletion of an item will take place when:

* An item is being defined through the `.set()` method and if the `maxSize` has been exceeded, the Least Recently Used item will be destroyed.

* Or when the `.get()` method is activated. If the item is within the Cache, it will then check whether the `insertedOrUpdatedAt` of the Node is still valid based on the configured `maxAge`. If not, the item will be removed.

* Or when you actively use the `.prune()` method. But using this option could impose a big performance hit. It will iterate through each item and validate whether it should be deleted based on the `maxAge`.

However, the idea behind the Lru Cache is to cache. If you are using the `.get()` method on a frequent basis, this shouldn't impose an issue. If you don't, you can either use the `.prune()` method or validate whether you actually need the Lru Cache.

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

Go over each item and check whether the `maxAge` has surpassed.

`O(n)`

```javascript
const lruCache = new LruCache()

lruCache.prune()
```