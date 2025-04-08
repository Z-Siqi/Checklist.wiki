# Privacy Policy

*Last updated: April 08, 2025*

This Privacy Policy describes what the app will do with the permissions, and how do your data will be used.

## User Data

All user data will be save in the app's database, it will NEVER be shared with any third party. All data from the user exists only locally, unless the user chooses to export (backup) the data (.zip file) and obtain a copy that can be moved at will.

Note: User data refers to all data stored in the `task-database` database (may include a `media` folder and the media files in the folder). All information created by users while using the app (such as tasks) is user data as defined here.

## Requested Permissions

* `VIBRATE` - Used to call the phone's hardware vibration components, such as some button click/interaction effects.
* `POST_NOTIFICATIONS` - Used to send notifications (reminder).
* `SCHEDULE_EXACT_ALARM` & `ACTION_REQUEST_SCHEDULE_EXACT_ALARM` - Used to ensure timely receipt of notifications (reminder). This permission is not necessary. If you mind, you can refuse authorization, but the reminder (Notification) you set may be delayed.
* `RECEIVE_BOOT_COMPLETED`- Restore `SCHEDULE_EXACT_ALARM` notification after boot.
* `WAKE_LOCK` - Used to ensure that notifications (reminders) are delivered on time as much as possible.
* `QUERY_ALL_PACKAGES` - Used to create a 'task detail' of open an application (only used when display a list of apps that can be launch).


### Detailed Instructions of High-risk or Sensitive Permission

Since Google Play considers `QUERY_ALL_PACKAGES` as a [high-risk or sensitive permission](https://support.google.com/googleplay/android-developer/answer/10158779), this is a statement on how this permission is used: 

* `QUERY_ALL_PACKAGES` permission is **only** used to display a list of apps that can be launch. This allow users to save selected app info that the user needs to access (open) in the future through the 'Tasks' card.

## Changes to this Privacy Policy

As more features may be added in the future, this Privacy Policy may be updated from time to time. Any changes will be updated on this page. It is recommended that you check this Privacy Policy regularly to learn of any changes. Changes to this Privacy Policy will take effect when they are posted on this page.

## Contacts

If you have any questions, please file an [issue](https://github.com/Z-Siqi/Checklist/issues) to ask.
