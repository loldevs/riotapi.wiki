Rtmp is the protocol which server and lobby client use to communicate.

# Opening a connection
First of all, you are going to need an auth token from the [[loginqueue]]. Refer to the module's documentation for a how-to.

Subclass RtmpClient and implement the callbacks `onReadException(Exception ex)`, `onAsyncWriteException(Exception ex)` and `extendedOnPacket(RtmpEvent packet)`. If you prefer to have them as no-ops, the class DefaultRtmpClient is what you are looking for.

Create an RtmpClient object by specifiyng the target host, port, and whether a secure connection should be used:
```java
Shard server = Shard.EUW;
RtmpClient client = new DefaultRtmpClient(server.prodUrl, Shard.RTMPS_PORT, true);
```

Connect the client and authenticate yourself:
```java
client.connect();
client.authenticate(user, pass, authKey, version);
```

If you specify an incorrect version for authenticate, the method will fail with a `ClientVersionMismatchException`. `ClientVersionMismatchException.getCurrentVersion()` will return the current version, and you can simply call authenticate() again with this new version.


# Registering channel listeners
The server occasionally send push messages to the client without specifying an invoke id. These messages will be sent over one of three channels: 
* `RtmpClient.clientNewsChannel`
* `RtmpClient.gameNewsChannel`
* `RtmpClient.broadcastChanel`

You can register an async channel listener in the form of `Consumer<AsyncMessageEvent>` with the addAsyncChannelListener methods. You can either just add a listener, which will accept all messages on all channels, or optionally specify a channel name or a custom filter with `Predicate<AsyncMessageEvent>`, which will only notify the listener of those events that pass the filter.


# Calling Services
Look [here](https://github.com/loldevs/leaguespec/wiki/RTMP-Service-Methods) for the full list of supported rtmp services.

## Synchronous
The classes in [rtmp.services](https://github.com/loldevs/riotapi/tree/master/rtmp/src/main/java/net/boreeas/riotapi/rtmp/services) implement synchronous calls to their respective services. The simplest way to access such a service wrapper is via RtmpClient - each Service class has an instance in there.

```java
GameService gameService = client.getGameService();
List<PracticeGame> customGames = gameService.listAllPracticeGames();
```

## Asynchronous
If you prefer async calls