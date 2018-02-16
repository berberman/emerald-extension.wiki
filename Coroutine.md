# Coroutine
```kotlin
launch(SchedulerThread) {
	coroutineContext[BukkitTaskCoroutineContext]?.taskId
	getDataFromServer()
}
suspend fun getDataFromServer(): String {
    val data = runBlocking {
	    delay(5000) //simulate get data
	    "233333"
	}
    return data
}
```
This library supplies two Coroutine Context: `SchedulerThread` , `ServerThread`.
## Scheduler Thread
Declareing this context represents that this coroutine will be dispatched in Bukkit Scheduler Thread.
## Server Thread
Declareing this context represents that this coroutine will be dispatched in Server Thread.  
* Please note that this thread can't be block, so you are not allowed to invoke any function that may block thread, such as `Thread.sleep()`.But, you can use any suspension normally. *
## Bukkit Task Coroutine Context
All coroutines are sent to `Bukkit Scheduler` to dispatch. You can get each coroutine's `BukkitTask` from this context, which is delegating to `BukkitTask`.