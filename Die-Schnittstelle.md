## REST API

* Create new message
  * `POST api.local/messages`
  * `BODY { text: string, author: string }`
  * responses
    * _201_ - `{ text: string, author: string, send_at: date }`
* Get all messages
  * `GET api.local/messages`
  * responses
    * _200_ - `[ { text: string, author: string, send_at: date } ]`

## Socket Communication

### Connection Establishment
  1. 'connection'
  2. 'register'({ username: string })

### Send Events

* 'send message'({ msg: string })

### Receive Events

* event(data)

> 'event_name'(payload_data)