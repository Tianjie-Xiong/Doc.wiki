1.引用
DLL User32.dll;
Library	User32.lib

2.Registers the device or type of device for which a window will receive notifications.

`HDEVNOTIFY RegisterDeviceNotificationA(`
  `HANDLE hRecipient,`
  `LPVOID NotificationFilter,`
  `DWORD  Flags`
`);`

[MSDN介绍说明](https://docs.microsoft.com/zh-cn/windows/desktop/api/winuser/nf-winuser-registerdevicenotificationa)

3.Parameters

    1.hRecipient
    2.NotificationFilter
        DEV_BROADCAST_HDR
    3.Flags
        DEVICE_NOTIFY_WINDOW_HANDLE = 0x00000000
        DEVICE_NOTIFY_SERVICE_HANDLE = 0x00000001
        DEVICE_NOTIFY_ALL_INTERFACE_CLASSES = 0x00000004