## REST API

#### Users
* Create new user
  * `POST api.local/users`
  * `BODY { username: string }`
  * responses
    * _201_ - `{ _id: string, username: string }`
* Get all users
  * `GET api.local/users`
  * responses
    * _200_ - `[ { _id: string, username: string } ]`

#### Messages
* Create new message
  * `POST api.local/messages`
  * `BODY { text: string, author: string, room: string }`
  * responses
    * _201_ - `{ _id: string, text: string, author: string, sent_at: date, room: string }`
* Get all messages
  * `GET api.local/messages`
  * responses
    * _200_ - `[ { _id: string, text: string, author: string, sent_at: date, room: string } ]`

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

* 'sendMessage'(`{ msg: Message }`)

### Receive Events

* 'sendMessageFailed'(`{ msg: string, error: {}, failedMsg: Message }`)
* 'newMessage'(`{ msg: Message }`)

***
> ### Declaration

> 'event_name'(payload_data)

> Message
```
  {  
    _id: string;  
    text: string;  
    author: string;  
    sent_at: Date;  
    room: 'default';  
  }
```

> Vote
```
  {  
    _id: string;  
    title: string;  
    creator?: string;  
    opened_at?: Date;  
    closed_at?: Date;  
    options: {  
      title: string;  
      description?: string;  
      yes_votes?: number;  
      no_votes?: number;  
      opinions: {  
        decider: string;  
        decision: boolean;  
      }[];  
    }[];  
  }
```