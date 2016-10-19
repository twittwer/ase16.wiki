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
  1. send 'connection' => io(http://api.local/)
  * send 'register'(`{ username: string }`)
  * receive 'registered'(`data`)
  * send 'joinRoom'(`{ room: 'default' }`)
  * received 'joinedRoom'(`{ 
      room: 'default', joined: bool, msg: string, 
      vote?: Vote, msgs?: Message[], from?: Date, to: Date 
    }`)

### Send Events

* 'sendMessage'(`{ room: 'default', msg: string }`)

### Receive Events

* 'newMessage'(`{ room: 'default', msg: Message }`)

> 'event_name'(payload_data)

> Message {
  _id: string;
  text: string;
  author: string;
  sent_at: Date;
  room: 'default';
}