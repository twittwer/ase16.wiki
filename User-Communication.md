## Component to Service
- login(username: string, callback(success: boolean))
- logout()
```
```
***
## Service to Backend
- connection()
- disconnect()
- register(data: User) => registered(data: user), registrationFailed()
```
User {
  _id?: string
  username: string
}
```
***
> ## Backend to Service
> - event(data: type)
> ```
> ```