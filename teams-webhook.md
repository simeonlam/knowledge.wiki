
### create webhook in teams
https://dotblogs.com.tw/stanley14/2018/08/04/Jenkins_O365_MSTeams

### curl to call incoming webhook
- [type of card](https://docs.microsoft.com/en-us/microsoftteams/platform/task-modules-and-cards/cards/cards-reference#example-office-365-connector-card)
- [message card sample](https://docs.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/connectors-using?tabs=cURL)
- [message-card-reference](https://docs.microsoft.com/en-us/outlook/actionable-messages/message-card-reference)
- [example](https://stackoverflow.com/questions/56853198/teams-invoke-webrequest-sending-base64-string-png-to-teams)

### [post msg from jenkins to webhook](https://identicalcloud.com/blog/how-to-send-notification-to-microsoft-teams-from-jenkins/)

### test with curl
```
curl -H 'Content-Type: application/json' -d '{"text": "Hello from: simeon"}' ${webhook_url}

```