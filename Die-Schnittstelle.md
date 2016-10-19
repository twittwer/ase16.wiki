## REST API

* Create new message
  * `POST api.local/messages`
  * `BODY { text: string, author: string }`
  * responses
    * _201_ - `{ text: string, author: string, sent_at: date }`
* Get all messages
  * `GET api.local/messages`
  * responses
    * _200_ - `[ { text: string, author: string, sent_at: date } ]`

## Socket Communication

### Connection Establishment
  1. 'connection'
  2. 'register'({ username: string })

### Send Events

* 'sendMessage'({ msg: string })

### Receive Events

* 'newMessage'(data)

> 'event_name'(payload_data)