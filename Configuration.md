Default configuration and very detailed manual is available in [reference.conf](https://github.com/KarelCemus/play-redis/blob/master/src/main/resources/reference.conf). It can be overwritten in your `conf/application.conf` file.







----------



If there exists non-empty `play.cache.redis.cluster` variable, i.e., there are actually defined some cluster nodes, then
`play-redis` connects to a cluster. Otherwise, it connects to a single redis instance defined in `host` variable.

| Key                                 | Type     | Default                         | Description                         |
|-------------------------------------|---------:|--------------------------------:|-------------------------------------|
| play.cache.redis.host               | String   | `localhost`                     | redis-server address                |
| play.cache.redis.port               | Int      | `6379`                          | redis-server port                   |
| play.cache.redis.database           | Int      | `1`                             | redis-server database               |
| play.cache.redis.timeout            | Duration | `1s`                            | conversion timeout applied by `SyncAPI` to convert `Future[T]` to `T`|
| play.cache.redis.dispatcher         | String   | `akka.actor.default-dispatcher` | Akka actor                          |
| play.cache.redis.configuration      | String   | `static`                        | Defines which configuration source enable. Accepted values are `static`, `env`, `custom` |
| play.cache.redis.password           | String   | `null`                          | When authentication is required, this is the password. Value is optional. |
| play.cache.redis.cluster            | Array    | `[]`                            | Defines servers in the cluster in properties `host` and `port`, optionally `password` |
| play.cache.redis.connection-string-variable | String   | `REDIS_URL`             | Name of the environment variable with the connection string. This is used in combination with the `env` configuration. This allows customization of the variable name in PaaS environment. Value is optional. |
| play.cache.redis.recovery           | String   | `log-and-default`               | Defines behavior when command execution fails. Accepted values are `log-and-fail` to log the error and rethrow the exception, `log-and-default` to log the failure and return default value neutral to the operation, `log-condensed-and-default` `log-condensed-and-fail` produce shorter but less informative error logs, and `custom` indicates the user binds his own implementation of `RecoveryPolicy`.        |

### Timeout

The `play-redis` is designed fully asynchronously and there is no timeout applied
by this library itself. However, there are other timeouts you might be interested in.
First, when you use `SyncAPI` instead of `AsyncAPI`, the `Future[T]` has to converted
into `T`. It uses [`Await.result`](https://www.scala-lang.org/api/current/scala/concurrent/Await$.html#result%5BT%5D(awaitable:scala.concurrent.Awaitable%5BT%5D,atMost:scala.concurrent.duration.Duration):T)
from standard Scala library, which requires a timeout definition. This is the `play.cache.redis.timeout`.
It is the invocation of the whole request into cache including the communication to Redis, data serialization,
and invocation `orElse` parts. If you don't want any timeout and your application logic cannot never timeout,
just set it to something really high.

The other timeouts you might be interested in are related to the communication to Redis, e.g., connection timeout
and receive timeout. These are provided directly by the underlying connector and `play-redis` doesn't affect them.
For more details, see
the [`Scredis` configuration](https://github.com/scredis/scredis/blob/master/src/main/resources/reference.conf#L27).

### Recovery policy

The intention of cache is usually to optimize the application behavior, not to provide any business logic.
In this case it makes sense the cache could be removed without any visible change except for possible
performance loss. In consequence, we think that **failed cache requests should not break the application flow**,
they should be logged and ignored. However, not always this is desired behavior. To resolve this ambiguity,
we provide `RecoveryPolicy` trait implementing the behavior to be executed when the cache request  fails.
By default, we provide two implementations. They both log the failure at first and while one produces
the exception and let the application to deal with it, the other returns some neutral value, which
should result in behavior like there is no cache. However, besides these, it is possible, e.g., to also
rerun a failed command. For more information see `RecoveryPolicy` trait.



## Running in different environments

This module can run in various environments, from the localhost through the Heroku to you own premise. Each of these has possibly different configuration. For this purpose, there 

### Connection settings on different platforms

In various environments there are various sources of the connection string defining how to connect to Redis instance.
For example, at localhost we are interested in direct definition of host and port in the `application.conf` file.
However, this approach does not fit all environments. For example, Heroku supplies `REDISCLOUD_URL` environment variable
defining the connection string. To resolve this diversity, the library expects an implementation of the `Configuration`
trait available through DI. By default, it enables `static` configuration source, i.e., it reads the settings from the
static configuration file. Another supplied configuration reader is `env`, which reads the environment variable such as
`REDIS_URL` but the variable name is configurable. To easy use on Heroku, we also provide `heroku` configuration
profile expecting `REDISCLOUD_URL` variable. To disable built-in providers you are free to set `custom` and supply your
own implementation of the `Configuration` trait.

### Running on Heroku

To enable redis cache on Heroku we have to do the following steps:

 1. add library into application dependencies
 2. enable `RedisCacheModule`
 4. set either `play.cache.redis.configuration: "heroku"` or  `play.cache.redis.configuration: "heroku-cloud"` depending whether your Heroku addon provides `REDIS_URL` or `REDISCLOUD_URL` environment variable.
 5. done, we can run it and use any of 3 provided interfaces

### Custom configuration source

However, there are scenarios when we need to customize the configuration to better fit our needs. Usually,
we might encounter this when we have a specific development flow or use a specific PaaS. To enable redis cache
implementation with customized configuration we have to do the following steps:

 1. add library into application dependencies
 2. enable `RedisCacheModule`
 4. set `play.cache.redis.configuration: custom`
 5. Implement `play.api.cache.redis.Configuration` trait
 6. Register the implementation into DI provider. This is specific for each provider. If you are using Guice, which is
 Play's default DI provider, then look [here](https://playframework.com/documentation/2.5.x/ScalaDependencyInjection#Advanced:-Extending-the-GuiceApplicationLoader).
 It gives you a hint how to register the implementation during application start.
 7. done, we can run it and use any of 3 provided interfaces