## USB Basic Concepts
* http://microchipdeveloper.com/usb:what-is-usb
* http://microchipdeveloper.com/usb:how-it-works
* https://docs.microsoft.com/en-us/windows-hardware/drivers/usbcon/usb-concepts-for-all-developers

**_TL;DR_**

### What makes a USB system?
A USB system is a unidirectional communications hierarchy consisting of of a single USB HOST and anywhere from 1 to 127 USB Devices. If more than one device is present one or more USB HUBs must be used. When used, a Hub will be considered one of the 127 Devices.
![USB System](https://raw.githubusercontent.com/qtxie/backup/master/USB_system.svg)

### Standard USB descriptors
A Universal Serial Bus (USB) device defines its capabilities and features through configurations, interfaces, alternate settings, and endpoints. 
* A USB device can have one or more USB configurations.
* A USB configuration defines the capabilities and features of a device, mainly its power capabilities and interfaces.
* A configuration can have one or more USB interfaces that define the functionality of the device.
* Each interface contains one or more endpoints, which are used to transfer data to and from the device. In addition, the interface contains alternate settings that define the bandwidth requirements of the function associated with the interface.
* An endpoint is a buffer on a USB device. The host can send and receive data to or from that buffer. 

A USB device provides information about itself in data structures called USB descriptors. The most commonly used descriptors include:

* Device Descriptor
* Configuration Descriptor
* Interface Descriptor
* Endpoint Descriptor
* String Descriptor
![Descriptor table](https://raw.githubusercontent.com/qtxie/backup/master/descriptor-table.svg)

## USB Port!
A USB device is represented as a USB port! in Red. You can perform standard USB operations (such as configuring the device, sending control requests, and transferring data to or from the device) on it.

### Enumerate Devices
Get all the USB devices connect to to Host.
```
device: query usb://
== [
      [
         path: platform-specific device path
         
         

