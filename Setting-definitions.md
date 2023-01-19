### On callback if report is duplicate
If cookies, full DOM, origin, referer, uri, user agent and IP are already known in the database either;
- Both save report and send alert
- Only save report
- Only send alert
- Don't save report or send alert

### Blocked domains
A list of blocked domains. If a callback fires of this domain it will not be saved or alerted. Seperate domains by a comma.

### Whitelist only domains
Only save and alert a report if the domain is in the whitelist. All others are dropped. Seperate domains by a comma.

### DOM Length in email or Telegram alert
The length of the DOM (source code) within an alert. An alert might be unreadable or blocked by your email client if the DOM is too long. Recommended size is 500. Put this on 0 to get full DOM.

### Email alerts to
The email the report alert is send to

### Bot Token
If you want to receive alerts in Telegram, u can setup your own bot. Send a `/newbot` message to @botfather on Telegram. Supply a name and username and u will receive a token.

### Chat ID
The ID of the chat where the bot needs to send the alerts. You can easily obtain this by sending a message to your own created bot on Telegram and then click on `get Chat ID` within ezXSS.

### Callback URL
You can supply a custom callback URL to alert. The whole report will be posted as an JSON string.

### Webhook URL
A webhook URL of either Discord or Slack can be added to receive alerts.

### Custom javascript
Add custom javascript next to ezXSS which will run once the payload is triggered.