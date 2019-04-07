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
      [  ;-- Device information block, usually this is Root Hub
         path: Device Path
         name: User friendly name
         device-class: Device Class
         vendor-id: Device Vendor ID
         product-id: Device Product ID
         serial-number: Serial Number
         ;-- Hub: all the devices connected to it
         ;-- Composite Device: all the interfaces. treat each interface as a device, just for convenience.
         devices: [
           [   ;-- Device information block
             same as the Device information block
           ]
           ...
         ]
      ]
      ...
   ]
```
A Sample:
```
devices: query usb://
== [
      [
         path: USB://ROOT_HUB30&VID8086&PID9DED&REV0030
         name: USB Root Hub (USB3.0)
         device-class: Hub
         vendor-id: 8086h
         product-id: 9DEDh
         serial-number: 0
         devices: [
           [
             path: USB://VID_2109&PID_2817&REV_03D3
             name: Generic USB Hub
             device-class: Hub
             vendor-id: 2109h
             product-id: 2817h
             serial-number: 0
             devices: [
               [
                 path: USB://VID_1209&PID_53C1&REV_0100
                 name: USB Coomposite Device
                 device-class: undefined      ;-- Define at interface level
                 vendor-id: 1209h
                 product-id: 53C1h
                 serial-number: "1687DBC3F859CCFFC36D5F71"
                 devices: [
                   [
                     path: HID://VID_1209&PID_53C1&REV_0100&MI_00
                     name: TREZOR Interface
                     device-class: undefined  ;-- Define at interface level
                     vendor-id: 1209h
                     product-id: 53C1h
                     serial-number: "1687DBC3F859CCFFC36D5F71"
                     devices: []
                   ]
                   [
                     path: HID://VID_1209&PID_53C1&REV_0100&MI_01
                     name: TREZOR U2F Interface
                     device-class: HID
                     vendor-id: 1209h
                     product-id: 53C1h
                     serial-number: "1687DBC3F859CCFFC36D5F71"
                     devices: []
                   ]
                 ]
               ]
               [
                 path: HID://VID_1BCF&PID_0005&REV_0014
                 name: USB Optical Mouse
                 device-class: HID
                 vendor-id: 1BCFh
                 product-id: 0005h
                 serial-number: 0
                 devices: []
               ]
             ]
           ]
           ...
         ]
      ]
      ...
   ]

;-- find the device we want
find-device: func [usb-devices][
    foreach dev usb-devices [
        set [path name type vendor product sn children] extract/index dev 2 2
        if all [
            type = 'HID
            vendor = 1209h
            product = 53C1h
        ][
            return path
        ]
        if path: find-device children [return path]
    ]
]

if path: find-device devices [
    port: open path
    insert port "hello world"
]
```
Get all the USB devices with a particular idVendor/idProduct combination.
```
TBD
```
### Open a USB device
TBD

### Communicate with USB device
TBD

### Get USB Descriptors
```
reflect port 'device
reflect port 'configuration
reflect port 'interface
reflect port 'endpoint
```
