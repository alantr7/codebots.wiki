Events are handled on a parallel thread.
To register an event handler, simply but `@event("NAMESPACE", "EVENT_NAME")` above a handler function.

```ts
@event("bot", "start")
function on_bot_start() {
  print("Bot has started!")
}
```