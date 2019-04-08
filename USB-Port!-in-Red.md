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
* Devices which have multiple interfaces are referred to as Composite Devices.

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
* Get all the USB devices connect to to Host.
```
device: query usb://
== [
      [  ;-- Device information block, usually this is Root Hub
         path: Device Path
         name: User friendly name
         class: Class defined in Device descriptor or Interface descriptor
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

_**TBD:**_ The format of the USB path is not decided yet. Here is a proposal:
```
USB://VID=xxxx&PID=xxxx&SN=xxxx&PORT=xx
VID:  vendor id
PID:  product id
SN:   serial number
PORT: port number (which port the device is connecting to) Should we use it?

Use `VID`, `PID` and `SN` should be able to identify a device uniquely.
Use `VID`, `PID` and `PORT` should be able to identify a device uniquely.
```

A Sample:
```
devices: query usb://
== [
      [
         path: USB://ROOT_HUB30&VID8086&PID9DED&REV0030
         name: USB Root Hub (USB3.0)
         class: Hub
         vendor-id: 8086h
         product-id: 9DEDh
         serial-number: 0
         devices: [
           [
             path: USB://VID_2109&PID_2817&REV_03D3
             name: Generic USB Hub
             class: Hub
             vendor-id: 2109h
             product-id: 2817h
             serial-number: 0
             devices: [
               [
                 path: USB://VID_1209&PID_53C1&REV_0100
                 name: USB Coomposite Device
                 class: undefined      ;-- 0x00, Define at interface level
                 vendor-id: 1209h
                 product-id: 53C1h
                 serial-number: "1687DBC3F859CCFFC36D5F71"
                 devices: [
                   [
                     path: USB://VID_1209&PID_53C1&REV_0100&MI_00
                     name: TREZOR Interface
                     class: vendor     ;-- 0xFF
                     vendor-id: 1209h
                     product-id: 53C1h
                     serial-number: "1687DBC3F859CCFFC36D5F71"
                     devices: []
                   ]
                   [
                     path: HID://VID_1209&PID_53C1&REV_0100&MI_01
                     name: TREZOR U2F Interface
                     class: HID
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
                 class: HID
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
* Get all the USB devices with a particular idVendor/idProduct combination. It will filter the result returns from `query usb://`. Just a convenience query.
```
query usb://VID_XXXX&PID_XXXX
```
A Sample:
```
devices: query usb://VID_1209&PID_53C1
== [
      [
         path: USB://VID_1209&PID_53C1&REV_0100
         name: USB Coomposite Device
         class: undefined      ;-- Define at interface level
         vendor-id: 1209h
         product-id: 53C1h
         serial-number: "1687DBC3F859CCFFC36D5F71"
         devices: [
           [
              path: USB://VID_1209&PID_53C1&REV_0100&MI_00
              name: TREZOR Interface
              class: vendor
              vendor-id: 1209h
              product-id: 53C1h
              serial-number: "1687DBC3F859CCFFC36D5F71"
              devices: []
            ]
            [
               path: HID://VID_1209&PID_53C1&REV_0100&MI_01
               name: TREZOR U2F Interface
               class: HID
               vendor-id: 1209h
               product-id: 53C1h
               serial-number: "1687DBC3F859CCFFC36D5F71"
               devices: []
             ]
         ]
      ]
   ]
```
### Open a USB device
You can open a USB device directly by using a USB path. This method is intended for those scenarios where you are doing a quick test - it allows you to avoid calling `query usb://` and worrying about filtering the list. If cannot find the device, will return NONE.

_NOTE_ This function has limitations: if multiple devices have the same IDs it will only give you the first one. 
```
open USB://VID_1209&PID_53C1&REV_0100
```
A sample:
```
open USB://VID_1209&PID_53C1
== make port! [
    spec: make object! [
        scheme: 'usb
        user-info: none
        host: "VID_1209&PID_53C1"
        port: none
        path: none
        target: none
        query: none
        fragment: none
        ref: USB://VID_1209&PID_53C1
    ]
    scheme: make object! [
        open: func [port [port!]][...]
        insert: func [
            port [port!]
            data [binary! string!]
        ][...]
        copy: func [port [port!]][...]
        close: func [port [port!]][...]
    ]
    actor: none
    awake: none
    state: make object! [
        state: 'init
        sub: none
        error: none
        closed?: false
        info: none
        configuration: 0
        interface: 0
        transfer-type: 'INTERRUPT
        endpoint: 1
        iso-packets: 0    ;-- Number of isochronous packets. For isochronous transfers only
        ;-- TBD, add more if needed
    ]
    data: none
]
```
If it's a composite device, you can also open it with a specified interface. If cannot find the device, will return NONE.
If find the device, but no such interface, will still return the a USB port! of this device.
```
open HID://VID_1209&PID_53C1&REV_0100&MI_01
```

### Communicate with USB device
* Open a USB device
```
dev: open USB://VID_1209&PID_53C1
== make port! [
    spec: make object! [
        scheme: 'usb
        user-info: none
        host: "VID_1209&PID_53C1"
        port: none
        path: none
        target: none
        query: none
        fragment: none
        ref: USB://VID_1209&PID_53C1
    ]
    scheme: make object! [
        open: func [port [port!]][...]
        insert: func [
            port [port!]
            data [binary! string!]
        ][...]
        copy: func [port [port!]][...]
        close: func [port [port!]][...]
    ]
    actor: none
    awake: none
    state: make object! [
        state: 'init
        sub: none
        error: none
        closed?: false
        info: none
        configuration: 0
        interface: 0
        transfer-type: 'INTERRUPT
        endpoint: 1
        iso-packets: 0    ;-- Number of isochronous packets. For isochronous transfers only
        ;-- TBD, add more if needed
    ]
    data: none
]
```

* Write data to the USB device
```
insert dev "Hello world"
insert dev #{1234abcd}
```
* Read data from the USB device
```
copy dev
```

* Config the device

If the device has multiple configurations or multiple interfaces. You can change it:
```
dev/state/configuration: 1
dev/state/interface: 1
```

Change the transfer type and endpoint is also allowed:
```
dev/state/transfer-type: 'BULK
dev/state/interface: 2
```

### Get USB Descriptors
You can get all the descriptors by using `reflect` on the USB port!.
```
reflect port 'device
reflect port 'configuration
reflect port 'interface
reflect port 'endpoint
```
A sample:
```
reflect dev 'device
== [
    USBVersion:         2.10
    DeviceClass:         0
    DeviceSubClass:      0
    DeviceProtocol:      0
    MaxPacketSize:       64
    Vendor:              1209h
    Product:             53C1h
    ProductVersion:      1.0
    Manufacturer:        "SatoshiLabs"   ;-- Original value: 0x01, We read the string form String descriptor 1
    Product:             "TREZOR"        ;-- Original value: 0x02
    SerialNumber:        "1687DBC3F859CCFFC36D5F71"
    NumConfigurations:   1
]
```