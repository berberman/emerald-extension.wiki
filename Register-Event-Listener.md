# Register Event Listener
```kotlin
registerCommands {
	command("aaa") {
		subCommand("a") { _, _ ->
			registerEvent {
				event<PlayerJoinEvent> {
					player sendMessage ChatColor.AQUA * "Hello,${player.name}!"
				}
			}
			true
		}
		val event = event<PlayerBedEnterEvent> {
			player sendMessage "♂"
		}
		subCommand("b") { _, _ ->
    		registerEvent(event)
			true
		}
		subCommand("c") { _, _ ->
			unregisterEvent(event)
			true
		}
		subCommand("d") { _, _ ->
			registerEvents {
				event<PlayerBedLeaveEvent> { }
				event<PlayerAdvancementDoneEvent> { }
				//...
			}
			true
		}
	}
}
```
Each of event listeners can be register or unregister dynamically. As code above, they are registered or unregistered as commands execute.
## event<T:Event>
This fuction replace to `PackingEvent` 's constructor. The scope after this function is `The Event.()->Unit`.
## registerEvent
Register a event.  
This function have two kinds of parameters.
* PackingEvent<T>
* ()->PackingEvent<T>

You don't need to new `PackingEvent` by your self, we provides `event<T>` function to help you.
## regsterEvents
This function provides DSL to register event listners, you can register many listeners once.
## unregisterEvent
This function is used to unregister listener, you have to save `PackingEvent` ‘s reference as you do so.