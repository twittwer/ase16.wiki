## Component to Service
- sendVote(vote: Vote, callback(success: boolean))
```
Vote {
  _id?: string
  title: string
  creator?: string
  opened_at?: Date
  closed_at?: Date
  room: string
  options: [
    {
      *title: string
      creator?: string
      yes_votes?: number
      no_votes?: number
      opinions?: [
        {
          decider: string
          decision: boolean
        }
      ]
    }
  ]
}
```
- sendOpinion(decisions: Decision[], callback(success: boolean))
```
Decision {
  option_title: string
  decision: boolean
}
```
- updateOptions(options: Option[], callback(success: boolean))
```
Option {
  title: string
}
```
***
## Service to Backend
- sendVote(data: VoteData) => sendVoteSucceeded(), sendVoteFailed()
```
VoteData {
  vote: Vote
}
```
- updateOptions(data: OptionData) => updateOptionsSucceeded(), updateOptionsFailed()
```
OptionsData {
  vote_id: string
  options: Option[]
}
```
- sendOpinion(data: OpinionData) => sendOpinionSucceeded(), sendOpinionFailed()
```
OpinionData {
  vote_id: string
  decisions: Opinion[]
}
```
***
## Backend to Service
- newVote(data: Vote)
- updateVote(data: Vote)