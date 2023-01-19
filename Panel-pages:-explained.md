# Main
### My dashboard
Your personal dashboard contains statistics on your personal payload reports. Use it to track the progress of your reports and stay informed on your payloads.

On this dashboard, only statistics of the payloads you hold in your account are counted. Payloads can be added to your account by admins via the Users page

### Account
Welcome to your account page! Here, you can manage your account settings, including your password and alerts.
Some simple things you can manage here, change your password, add or delete 2FA and logout of your account.

Next to that, its possible to change your alert settings. Here you can add your mail, Telegram, Slack or Discord to receive alerts once a payload you own is triggered. Only alert types that are activated by the admin are useable. 

Also note that, if you are a admin, or you run a single user ezXSS installation, it might be better adding your alert settings within the Admin -> Settings page. These will alert on any payload. 

### Payload
The payloads page lets you customize your payload settings, including extracting additional pages and managing white/blacklisted domains. Use it to edit what information your payloads collect.

The select box on the top of the pages makes it possible to switch between all your different payloads. Admins can assign you to more payloads within the Admin -> Users page.

You can find different ways of injecting your payload into websites, change what to collect and add custom javascript which is executed every time your payload gets loaded. 

Its also possible to extract additional pages by adding the url. Next to that you can block certain domains you dont want to get, or whitelist the domains you only want to receive alerts from.

# Admin
### Dashboard
The admin dashboard contains various statistics and tools to help you manage and monitor the ezXSS platform.

This dashboard contain statistics of _all_ reports within ezXSS.

### Settings
The admin settings page allows you to customize and configure various aspects of the ezXSS platform.

On the global payloads settings you can allow which types of data a user is allowed to collect on their payloads. Its also possible to add custom javascript which will be added to all payloads.

Next to that there are options about alerting. In the global alert settings you can add your mail, Telegram, Slack or Discord to receive alerts once _any_ payload is triggered. If you only want alerts on your own payloads, you need to change these settings in your accounts settings page. Under this you can manage which alerting options are enabled and allowed to be used within the platform.

At the callback alert settings you can add a link which will be called once a payload is triggered. All the reports data will get posted to that link as JSON.

The kill switch can completely kill the ezXSS platform. Any page requested to the webserver will result in a 404. To revert this, you can add /?pass=<the password you've setup> to any link and the platform will return. 

## Users
The users page lets you create and edit user accounts within ezXSS. Use it to manage user permissions and payloads.

Add or edit user data. Within the edit panel you can also add payloads which the user is allowed to use and view.

# Reports
## All reports
The reports page allows you to view, search, share, and delete all of your payload's reports. Use it to track important data and to share reports with your stakeholders.

You can also filter on specific payloads you hold using the dropdown on the top of the page.

This does not hold archived reports.

## Archived reports

The reports page allows you to view, search, share, and delete all of your payload's reports. Use it to track important data and to share reports with your stakeholders.

You can also filter on specific payloads you hold using the dropdown on the top of the page.

This only holds archived reports.
