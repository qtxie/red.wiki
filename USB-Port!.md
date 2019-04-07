## USB Basic Concepts
* http://microchipdeveloper.com/usb:what-is-usb
* http://microchipdeveloper.com/usb:how-it-works
* https://docs.microsoft.com/en-us/windows-hardware/drivers/usbcon/usb-concepts-for-all-developers

_TL;DR_

### What makes a USB system?
A USB system is a unidirectional communications hierarchy consisting of of a single USB HOST and anywhere from 1 to 127 USB Devices. If more than one device is present one or more USB HUBs must be used. When used, a Hub will be considered one of the 127 Devices.
![](https://raw.githubusercontent.com/qtxie/backup/master/USB_system.svg)

### USB device layout
A Universal Serial Bus (USB) device defines its capabilities and features through configurations, interfaces, alternate settings, and endpoints.
* A USB configuration defines the capabilities and features of a device, mainly its power capabilities and interfaces.
* A configuration can have one or more USB interfaces that define the functionality of the device.
* Each interface contains one or more endpoints, which are used to transfer data to and from the device. 