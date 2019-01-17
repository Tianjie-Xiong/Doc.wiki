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

4.[DEV_BROADCAST_HDR](https://docs.microsoft.com/zh-cn/windows/desktop/api/dbt/ns-dbt-_dev_broadcast_hdr)

   dbch_devicetype

5.struct   
 [DEV_BROADCAST_DEVICEINTERFACE](https://msdn.microsoft.com/23e6b2b9-2053-4dfa-9c0a-283279f086b8)

 [DEV_BROADCAST_HANDLE](https://msdn.microsoft.com/5e542abc-8db3-4251-8b68-11456aa2da5e)

 [DEV_BROADCAST_OEM](https://msdn.microsoft.com/32d72002-1e67-4f72-8821-6712eb898e7d)

 [DEV_BROADCAST_PORT](https://msdn.microsoft.com/b8789f1c-7d82-4637-bdb0-016a22b3bc8a)

 [DEV_BROADCAST_VOLUME](https://msdn.microsoft.com/b8789f1c-7d82-4637-bdb0-016a22b3bc8a)
