Agents communicate with other servers and translate that protocol into a generic format understandable by the Halibot core and modules.

## Agent API

The following are functions that can be implemented by an agent developer

### `init()`

### `deinit()`

### `fromBase()`

## Message Format


Example:
```
{
  "body": "richteer is not very smart man",
  "type": "message",
  "author": "OstentatiousInsomniac",
  "context": {
      "agent": "sleek1",
      "protocol": "xmpp",
      "whom": "foo@conference.xmpp.bar.biz"
  },
  "misc": {},
  "raw": None
}
```