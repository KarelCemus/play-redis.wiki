# Redis Cache module for Play framework

By default, [Play framework 2](http://playframework.com/) is delivered with EHCache module implementing
[SyncCacheApi and AsyncCacheApi](https://playframework.com/documentation/2.6.x/ScalaCache).
This module enables use of the **redis-server**, i.e., key/value cache, within the
Play framework 2. Besides the backward compatibility with all Play's cache APIs,
it introduces more evolved API providing lots of handful operations. Besides the basic methods such as
`get`, `set` and `remove`, it provides more convenient methods such as `expire`, `exists`, `invalidate` and much more.

The implementation builds on the top of Akka actor system, it is **completely non-blocking and asynchronous** under the hood, though it also provides blocking APIs to ease the use. Furthermore, the library supports several configuration providers to let you easily use `play-redis` on localhost, Heroku, as well as on your premise.


## Provided APIs

This library delivers a single module with following implementations of the API. While the core
of the framework is **fully non-blocking**, most of the provided facades are **only blocking wrappers**.

<center>

|    | Trait                                | Language | Blocking     | Features |
| -- | ------------------------------------ | :------: | :----------: | :------: |
| 1. | `play.api.cache.redis.CacheApi`      | Scala    | *blocking*   | advanced |
| 2. | `play.api.cache.redis.CacheAsyncApi` | Scala    | non-blocking | advanced |
| 3. | `play.api.cache.SyncCacheApi`        | Scala    | *blocking*   | basic    |
| 4. | `play.api.cache.AsyncCacheApi`       | Scala    | non-blocking | basic    |
| 5. | `play.cache.SyncCacheApi`            | Java     | *blocking*   | basic    |
| 6. | `play.cache.AsyncCacheApi`           | Java     | non-blocking | basic    |

</center>

First, the `CacheAsyncApi` provides extended API to work with Redis and enables **non-blocking** 
connection providing results through `scala.concurrent.Future`.
Second, the `CacheApi` is a thin **blocking** wrapper around the asynchronous implementation.
Third, there are other implementations supporting contemporary versions of the `CacheApi`s 
bundled within Play framework. Finally, `play-redis` also supports Java version of the API.


# How to Start

1. Add this library into your project
2. [[Integrate the module|Integration Guide]] and expose APIs
3. See the [[configuration options|Configuration]]
4. [[Browse examples of use|How-to-Use]]
