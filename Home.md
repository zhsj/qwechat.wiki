# QWeChat

## Technicals

* Systray

    Use QSystemTrayIcon

* Notification

    QtWebkit original notification will cause another icon shown in systray. Maybe a bug!

    So we use the QSystemTrayIcon.showMessage to display notifications. However, this type of message
    can't contain a custom icon that I hope it's user avatar.

    And there may be a bug in QSystemTrayIcon Message. The click event is not triggered. see 
    [#1](https://github.com/zhsj/qwechat/issues/1)
