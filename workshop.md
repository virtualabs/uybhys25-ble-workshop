---
marp: true
theme: qb
class:
header: '![height:50px](img/qb.png)'
paginate: true
style: @import url('./css/font-awesome.min.css');
footer: <b>UYBHYS 2025</b> <img src="images/cc-logo.png" style="width: 80px; vertical-align: -5px; margin-left: 20px; margin-right: 20px;"/> Romain Cayre, Damien Cauquil
---
<!-- paginate: false -->
<!-- class: title -->

# BLE Hacking with WHAD

##### How to control devices with a few lines of Python

<img style="width:20%" src="images/unlock2025logo.png" />

---
<!-- paginate: true -->
# Who are we ? 

**Romain Cayre**, LAAS-CNRS / INSA Toulouse
  - maintainer of *Mirage*, a popular BLE swiss-army tool
  - loves *cross-protocol attacks* (*Wazabee*)

##

**Damien Cauquil**, Quarkslab
  - maintainer of *Btlejack*, another BLE swiss-army tool
  - loves reversing stuff, including *embedded systems*

---

# Agenda

- Workshop setup
- Bluetooth Low Energy 101 *(TLDR version)*

<br>

- **Exercise #1: <i>Where's Waldo ?</i>**
- **Exercise #2: <i>Sputnik</i>**
- **Exercise #3: <i>You've got a message</i>**

---
# WHAD 

![width:1000px](./images/whad-overview.png)

- Harmonised Host / RF Hardware **communication protocol**
- **Python library** supporting multiple wireless protocols
- Multiple user-friendly **CLI tools** that can be combined
- Set of firmwares for **various hardware devices**

---
#### In this workshop, we will focus on BLE python API for tools and exploits development

<center>Feel free to take a look on the corresponding CLI tools and the other supported protocols if you enjoy WHAD ! </center>

---

# Hardware requirements

- Computer or VM running a **Linux** operating system
- nRF52 USB Dongle with **ButteRFly** installed
- USB Bluetooth Low Energy **dongle** or **embedded Bluetooth adapter**

![width:500px](images/requirements.png)

---
# Installing WHAD locally

<div style="float:left; width:65%;">

Installing whad-client is as simple as running:

<pre style="width:fit-content; ">
    <code>$ mkdir whad-workshop && cd whad-workshop
$ python3 -m venv venv
$ source venv/bin/activate
(venv) $ pip install whad
(venv) $ winstall --rules all</code>
</pre>
</div>

<img src="images/whad-logo.png" style="float:right; width:25%;"/>


---
<!-- footer: <b>UYBHYS 2025</b> <img src="images/cc-logo.png" style="width: 80px; vertical-align: -5px; margin-left: 20px; margin-right: 20px;"/> Romain Cayre, Damien Cauquil -->

# WHAD resources


- **Local AP**: 
  - **SSID**: WhadAP_Doc /  **password:** workshop

- **Documentation**: [whad.workshop/docs](whad.workshop/docs)
- **Slides**: [whad.workshop/slides](whad.workshop/slides)
- **Virtual machine**: [whad.workshop/vm.ova](whad.workshop/vm.ova)
  - **login**: whad / **password**: password
  (QWERTY keyboard by default)
- **Mini-client**: [whad.workshop/watch.py](whad.workshop/watch.py)

--- 

# Check your setup

`whadup` / `wup` is one of the CLI tools provided by WHAD, used to list the available interfaces and their capabilities.

Run the following command to detect supported devices:

```sh
$ wup
[i] Available devices
- hci0
  Type: Hci
  Index: 0
  Identifier: hci0
```

---

<!-- _class: lead -->

## Bluetooth Low Energy 101

#### (TLDR version)

---

# Bluetooth Low Energy


<img style="width:40%; float:left;margin-top:10%;" src="images/ble-logo.png" />

<div style="width:60%; float:right; font-size:0.8em;" >
<ul>
<li>Same frequency band as WiFi and ZigBee <em>(2.40 - 2.48 GHz)</em></li>
<li>Widely supported <em>(smartphones, cars, headphones, TVs, ...)</em></li>

<li>Pretty easy to understand <em>(but it's getting more and more complex)</em></li>
<li>Easy to use:
    <ul>
      <li>most laptop's motherboards embed a Bluetooth adapter</li>
      <li>USB Bluetooth dongles can also be used</li>
    </ul>
  </li>
  </ul>
</div>

---

# Versions vs. Time vs. range

<br><br>

![width:1200px](images/ble-timeline.png)

---

# Device role(s)



<div style="width:55%; float:left; font-size:0.8em;" >
<br />

- **Advertiser**: <u>only advertise itself</u> 
*(does not accept connections)*

- **Observer**: <u>only search for devices</u> *(does not initiate connection)*

- **Peripheral**: advertise itself and <u>accept connections</u>

- **Central**: search for devices and <u>initiate connections</u>

</div>

<img style="width:40%; float:right;margin-top:3%;" src="images/ble-roles.png" />

<div style="width:100%;float:left;">

Some devices implement both the **Peripheral** and **Central** roles.
</div>

---

# BLE device advertisements

<img width="60%" src="images/advertisements.png" />

- Two types of PDU sent by BLE devices:
    - **Advertisement PDUs**: *ADV_IND*, *ADV_DIRECT_IND*, *ADV_NONCONN_IND*, etc...
    - **Scan-related PDUs** (active mode): *SCAN_REQ* and *SCAN_RSP*


---

# BLE channels 

<img width="100%" src="images/channels.png" />


- Advertisement and Scan PDUs are sent (at least) on **advertising channels** (**37**, **38**, **39**)

--- 
# Connected mode

- BLE devices can establish a **point to point** connection based on a **Central / Peripheral topology**
- Connection relies on a **channel frequency algorithm** to prevent interferences with WiFi / other connections (hard to sniff !)

![width:670px](images/connected.png)

---

# Connectable device state machine

<br>
<center>

![width:1000px](images/ble-flow.png)

</center>
<br><br>
<center>Most devices only accept a single connection at a time.</center>

---

# GATT hierarchy

<center>

![width:1100px](images/ble-structure.png)

</center>

---

# Central drives communication

<center>

![width:750px](images/ble-comm.png)

</center>

---

# Write and Read Request & Commands

<div style="font-size:0.8em;"> 

- **Central** acts as a GATT client / **Peripheral** acts as a GATT server
- Most of the time, **Central** initiates the data exchange with **Peripheral** with a set of requests & commands:

</div>

<img src="images/gatt_req.png" style="width:70%">

---
# Notifications / Indications

<div style="font-size:0.8em;"> 

- **Peripheral** can notify to the **Central** that an attribute has changed using *Notification* and *Indication*.
- First, the **Central** subscribe to notification (or indication) for a given characteristic by writing into a descriptor.
- Then, at any time, **Peripheral** can transmit either a **Notification** (no response) or an **Indication** to notify a change:

</div>

<img src="images/gatt_not.png" style="width:70%">


---

# BLE pairing vs bonding

- Bluetooth Low Energy **pairing** allows to negotiate security keys (e.g., encryption) to encrypt and authenticate the link

- Bluetooth Low Energy **bonding** is a variant of BLE pairing where the devices will store the distributed keys for later use


---

# BLE pairing overview

![width:730px](images/pairing.png)

---

<!-- _class: lead -->

## Python scripting

---

# Python API 101

- WHAD provides an user-friendly Python API if you want to write your custom scripts

- Very convenient way to automate things or implement complex behaviours !


---
# Devices & connectors

Start by initating the communication with your RF hardware:

- **Communicating with ButteRFly device**: 
```python
from whad.device import Device
dev = Device.create("uart0")
```


- **Communicating with HCI device**: 
```python
from whad.device import Device
dev = Device.create("hci0")
```

---
# Devices & connectors

Then, you can use a dedicated **connector** <br>(Scanner, Central, Peripheral, Sniffer...) that will expose <br>a *specialized API*:

```python
from whad.ble import Scanner
scanner = Scanner(dev)
```

```python
from whad.ble import Central
central = Central(dev)
```

---
# Closing a connector
You can properly close a connector using the `close()` method:

```python
from whad.device import Device
from whad.ble import Central

try:
  dev = Device.create("uart0")
  central = Central(dev)
  while True:
    pass
except KeyboardInterrupt:
  central.close()
```

---
# Discovering BLE devices

To discover surrounding BLE devices, instantiate <br>a `Scanner` connector and use the `discover_devices()`<br>method:

```python
from whad.device import Device
from whad.ble import Scanner

with Scanner(Device.create("hci0")) as scanner:
    for device in scanner.discover_devices():
        print(device.address, "->", device.name)
```

---
# Sniffing BLE advertisements

To sniff BLE advertisements transmitted by surrounding devices, instantiate a `Sniffer` connector, configure it and iterate over the `sniff()` method:

```python
from whad.device import Device
from whad.ble import Sniffer

sniffer = Sniffer(Device.create("uart0"))
sniffer.configure(advertisements=True, connection=False)
sniffer.start()

for pkt in sniffer.sniff():
  print(f"{repr(pkt)}")
```


---
<!-- _class: handson -->
# Exercice 1: where's Waldo ? 

<img src="images/waldo.jpg" style="width:20%; float:left;">

<div style="width:80%; float:right">

- One of the **Advertiser** transmitting in the room is named *Waldo*... but where's Waldo?
- Write a first script to discover its BD address using the `Scanner` connector.
- Write a second script to discover its BD address using the `Sniffer` connector.

</div>

---
# Connecting to a device

Connecting to a BLE device is as simple as instantiating <br>a `Central` connector and calling the `connect()` method:

```python
from whad.device import Device
from whad.ble import Central

central = Central(WhadDevice.create("hci0"))
target = central.connect('11:22:33:44:55:66', random=True)
```


---
# Discovering a GATT profile

```python
from whad.device import Device
from whad.ble import Central

central = Central(WhadDevice.create("hci0"))
target = central.connect('11:22:33:44:55:66')

if target is not None:
    # Discover and display the profile
    target.discover()
    print("[i] Discovered profile")
    for service in target.services():
        print('-- Service %s' % service.uuid)
        for charac in target.characteristics():
            print(' + Characteristic %s' % charac.uuid)
```

---
# Find characteristic by UUID

You can easily access a specific characteristic from its UUID:

```python
from whad.ble.profile import UUID

# [...] 

# Retrieve the DeviceName characteristic object
device_name = target.get_characteristic(UUID(0x1800), UUID(0x2A00))
print(device_name.name)
```

---
# Reading a characteristic value

Once you got your characteristic object, you can read the characteristic value using:
```python
# Reading the remote device name
device_name = target.find_characteristic_by_uuid(UUID(0x2A00))
print(device_name.value)
```
<br>

It will trigger a *read request* for the corresponding characteristic (or several if values are longer than the MTU), even if you have no read access !


---
# Writing into a characteristic value

Writing to a characteristic’s value is quite as simple as reading it, we just set the characteristic’s value attribute and it starts a GATT write operation:
```python
device_name = target.find_characteristic_by_uuid(UUID(0x2A00))
device_name.value = b"pwnd"
```

By default, it will trigger a *write request*. If you want to use *write command* (no response), use:
```python
device_name = target.find_characteristic_by_uuid(UUID(0x2A00))
device_name.write(b"pwnd", without_response=True)
```


---
<!-- _class: handson -->
# Exercice 2: Earth to Sputnik 

<div style="width:100%%; float:center;">
 - We bought a bunch of iTag, a "smart" device connected to your smartphone that can emit an ugly beep to help you retrieve your lost items.
</div>

<img src="images/itag.webp" style="height:250px; float:center;">

<div style="width:100%%; float:center;">
- Find a way to connect to one of them and make it beep !
</div>


---
# Subscribing for notifications


To subscribe for notification, start by writing a callback:
```python
def notification_callback(charac, value: bytes, indication=False):
  print(f"Charac. {charac.name} value changed to {value.hex()}")
```

Then, subscribe for notification using:

```python
device_name = target.find_characteristic_by_uuid(UUID(0x2A00))
if device_name.can_notify():
    if device_name.subscribe(notification = True,
                             callback = notification_callback):
      print("[i] Successfully susbcribed !")
    else:
      print("[i] An error occured.")
```

---
# Subscribing for indication

To subscribe for indication, callback is very similar:
```python
def indication_callback(charac, value: bytes, indication=False):
  # indication parameter equals True
  print(f"Charac. {charac.name} value changed to {value.hex()}")
```

Then, subscribe for indication:

```python
device_name = target.find_characteristic_by_uuid(UUID(0x2A00))
if device_name.can_indicate():
    if device_name.subscribe(indication=True,
                             callback = indication_callback):
      print("[i] Successfully susbcribed !")
    else:
      print("[i] An error occured.")
```

---
# Unsubscribing

Both for indication and notification, you can unsubscribe at any time using:
```python
# Unsubscribe from notifications or indications
if device_name.unsubscribe():
    print(f"Successfully unsubscribe from charac. {device_name.uuid}")
  ```


---
# Monitoring in and out traffic

You can attach a callback to monitor all the incoming and outgoing traffic while using a connector:
```python
def processing_callback(pdu):
  pdu.show()

central.attach_callback(processing_callback)
```


---
<!-- _class: handson -->
# Exercice 2: Sputnik to Earth 

- The iTag button press is handled with a notification, but the stack implementation is weird and has no descriptors, so you can't subscribe to it.

- Notifications are transmitted as soon as the button is pressed, but how to process the packet ? 

- Find a way to connect to one of the iTag and display a message indicating when the button has been pressed.


---
# Using PCAP monitor

You can also easily export the traffic into a PCAP file using the PCAP monitor:
```python
from whad.common.monitors import PCAPMonitor

pcap_monitor = PCAPMonitor("out.pcap")

# Attach monitor to a Central object and start monitoring
pcap_monitor.attach(central)
pcap_monitor.start()

# [...]
# Stop the monitor
pcap_monitor.stop()
```

---
# Using Wireshark monitor

Similarly, you can watch the live traffic through wireshark using another monitor:
```python
from whad.common.monitors import WiresharkMonitor

ws_monitor = WiresharkMonitor()

# Attach & start the monitor
ws_monitor.attach(central)
ws_monitor.start()

# [...]
# Stop the monitor
ws_monitor.stop()
```

---
<!-- _class: handson -->
# Exercice 3: you got a message !

<img src="images/watch.jpg" style="width:20%; float:left;">

<div style="width:80%; float:right">

- We bought some cool smartwatches with nice features:
  - "pair"
  - read the device ID 
  - read the firmware version
  - change the watchface
  - display a SMS on the screen

</div>

---
<!-- _class: handson -->
# Exercice 3: you got a message !

- You can download the vendor application (MyKronoz) to test the different features. 
**or**
- Use our small python client if you don't like installing shady app on your phone !

  ```
  wget http://whad.workshop/watch.py
  ```

---
<!-- _class: handson -->

# Discover the clients

Scan for a compatible device:
```
$ ./watch.py 
ZeFit#12345:  74:da:ea:91:47:e3
```

Connect to the device and play with commands:
```
./watch.py -a 74:da:ea:91:47:e3
[i] Connected to  74:da:ea:91:47:e3 !
[i] Available commands: 
  [...]
  - wireshark [start|stop]: start or stop wireshark
  - watchface [0-7]: Change watchface
  - sms <sender> <message>: Send an SMS            
  [...]
[[ 74:da:ea:91:47:e3 ]] ~> watchface 6
[[ 74:da:ea:91:47:e3 ]] ~> sms Hacker HelloWorld
```

---
<!-- _class: handson -->

# Analyze a feature
Choose some features to reproduce and analyze them by monitoring the traffic with wireshark:
```
[[ 74:da:ea:91:47:e3 ]] ~> wireshark start
[[ 74:da:ea:91:47:e3 ]] ~> sms Hacker HelloWorld
```

![width:650px](img/wireshark.png)

---
<!-- _class: handson -->

# Hack the world !

- Try to reproduce the features and control your target using a python script

- Emulate your device using a python script and connect it using your client !

---


## Thank you !
