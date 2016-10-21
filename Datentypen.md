```
Vote {
  _id: string
  title: string
  creator: string
  opened_at: Date
  closed_at: Date
  room: string
  options [
    {
      title: string
      creator: string
      yes_votes: number
      no_votes: number
      opinions [
        {
          decider: string
          decision: boolean
        }
      ]
    }
  ]
}
```