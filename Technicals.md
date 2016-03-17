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

* Clip Copy

    WeChat Web uses `ZeroClipboard`, which depends on Flash. And we should replace it with
    [`Document.execCommand()`](https://developer.mozilla.org/en-US/docs/Web/API/Document/execCommand).

    Maybe we can inject something into the
    [`ngClipboard` module](https://github.com/MaskRay/wechatircd/blob/4f6730f366573ba63167852c7b014d75b342d869/orig/webwxApp2aeaf2.pretty.js#L8038)

    Inject method can refer the [`electronic-wechat`](https://github.com/geeeeeeeeek/electronic-wechat/pull/13)