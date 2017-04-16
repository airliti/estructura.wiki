Least Recently Used Cache.

----

* [Introduction](#introduction)

* [Require](#require)

* [Constructor](#constructor)

* [Operation](#operation)

----

### Introduction

To keep the `LruCache` as performant as possible, a trade-off has been implemented to do so. The removal / deletion of an item will take place when:

* An item is being defined through the `.set()` method and if the `maxSize` has been exceeded, the Least Recently Used item will be destroyed until the `maxSize` criteria has been met.

* When the `.get()` method is activated. If the item is within the Cache, it will then check whether the `insertedOrUpdatedAt` of the Node is still valid based on the configured `maxAge`. If not, the item will be removed.

* If you use the `.delete()` method.

* Or when you actively use the `.prune()` method. But using this option could impose a big performance hit. It will iterate through each item and validate whether it should be deleted based on the `maxAge`.

However! The idea behind the Lru Cache is to store the most useful data by discarding the Least Recently Used item. If you use the `.get()` method on a frequent basis in combination with a well configured `maxSize` and `maxAge` the trade-off shouldn't impose a problem.

### Require

```javascript
const LruCache = require('estructura/lru-cache')
```

### Constructor

```javascript
/**
 * @param {{maxSize: Number, maxAge: Number}} cacheConfig 
 *     Both the "maxSize" and "maxAge" are set to Infinity by default. The "maxAge" should
 *     be specified in Milliseconds.
 */
const lruCache = new LruCache({maxSize: Number, maxAge: Number})
```

### Operation

* [#.maxSize](#maxsize)
* [#.maxAge](#maxage)
* [#.get](#get)
* [#.getOrCreate](#getorcreate)
* [#.getOrCreateSync](#getorcreatesync)
* [#.set](#set)
* [#.has](#has)
* [#.delete](#delete)
* [#.prune](#prune)
* [#.on](#on)

**Note**: the use of a `Function` or `Object` as an unique identifier is supported.

#### #.maxSize

```javascript
const lruCache = new LruCache({maxSize: 8})
```

```javascript
const lruCache = new LruCache()
lruCache.maxSize = 8
```

#### #.maxAge

Milliseconds.

```javascript
const lruCache = new LruCache({maxAge: 60 * 1000})
```

```javascript
const lruCache = new LruCache()
lruCache.maxAge = 60 * 1000
```

#### #.get

`O(1)`

```javascript
const lruCache = new LruCache()
lruCache.set('Key-01', 'I am A.')

lruCache.get('Key-01')
>>> I am A.
```

#### #.getOrCreate

A combination of `.get()` plus `.set()`, and if you do this manually probably `.has()`. If the item can't be retrieved through using the `.get()` method, the supplied function will be executed and the returned value will be stored in the Cache.

`O(1)`

```javascript
const lruCache = new LruCache()

const aValue = await lruCache.getOrCreate('Key-01', async() => 'I am A.')
>>> I am A.
```

Use the `.getOrCreateSync` method if the supplied function doesn't need to be asynchronous, as it would in this example.

#### #.getOrCreateSync

Same as `.getOrCreate` but synchronous. The use of the `await` and `async` is unnecessary. 

`O(1)`

```javascript
const lruCache = new LruCache()

const aValue = lruCache.getOrCreateSync('Key-01', () => 'I am A.')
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

#### #.on

Use the `dispose` event to cleanup after an item is removed from the Cache.

```javascript
const lruCache = new LruCache({maxSize: 1})
lruCache.on('dispose', (aValue, uniqueId) => {
    console.log(aValue) // = "I am being disposed."
})

lruCache.set('Key-01', 'I am being disposed.')
lruCache.set('Key-02', 'Push Key-01 out of the Cache.')
```