# Technicals

* Systray

    Use QSystemTrayIcon

* Notification

    QtWebkit original notification will cause another icon shown in systray. Maybe a bug!

    <del>So we use the QSystemTrayIcon.showMessage to display notifications. However, this type of message
    can't contain a custom icon that I hope it's user avatar.</del>

    <del>And there may be a bug in QSystemTrayIcon Message. The click event is not triggered. See 
    [#1](https://github.com/zhsj/qwechat/issues/1)</del>

    Now we draw a notification window without system Notification API. See `popup.py` file.
