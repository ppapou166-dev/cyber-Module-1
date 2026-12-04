My HP OmniBook X Flip has the following ports:

* USB-A port: Used to connect external devices.
* USB-C ports: Used for data transfer, charging and connecting displays.
* HDMI port: Used to connect an external monitor or television.
* 3.5 mm headphone jack: Used to connect headphones.

2. How does your computer connect to the network?

My HP laptop connects to the network using Wi-Fi.

3. Identify all the ports on your home router.

* RJ45 LAN ports.
* WAN/Internet port.
* Power port.
* Fiber-optic connection (if available).

4. What type of connection does your router use to reach your ISP?

My router uses a fiber-optic connection (if connected to a fiber network).

5. How does your computer connect to the ISP?

My HP laptop connects to the router through Wi-Fi. The router connects to the Internet Service Provider (ISP) through its Internet connection.



2
Pin   T568A                          T568B
1       White                       Green White/Orange
2       Green                        Orange
3       White/Orange         White/Green
4        Blue                          Blue
5       White/Blue              White/Blue
6       Orange                       Green
7       White/Brown            White/Brown
8       Brown                          Brown



3
Exercise 3.2 – Identify an Ethernet Cable
1. Wire order on the first end (T568B):
White/Orange
Orange
White/Green
Blue
White/Blue
Green
White/Brown
Brown
2. Wire order on the second end (T568B):
White/Orange
Orange
White/Green
Blue
White/Blue
Green
White/Brown
Brown
3. Which wiring standard is used?
The cable uses the T568B wiring standard on both ends.
4. Is it straight-through or crossover?
It is a straight-through Ethernet cable because both ends use the same wiring standard.

4
Network topology:
Laptop → Switch 1 → Switch 2 → Router → ISP Modem
Answers
1. Laptop → Switch: Straight-through cable.
A straight-through cable is used because the laptop and the switch are different types of devices.
2. Switch → Switch: Crossover cable.
A crossover cable is traditionally used because both devices are the same type of device (two switches).
3. Switch → Router: Straight-through cable.
A straight-through cable is used because the switch and the router are different types of devices.
4. Router → ISP Modem: Straight-through cable.
A straight-through cable is used to connect the router to the ISP modem.

Connection Cable type
Laptop → Switch Straight-through
Switch → Switch Crossover
Switch → Router Straight-through
Router → ISP Modem Straight-through



5

Step 5 – Pick the Medium and Transceiver

(a) 10G DAC (Direct Attach Copper) with SFP+ connectors – cheapest option for a short distance in the same rack.

(b) QSFP 40G transceivers with fiber optic cable – suitable for a 40 Gbps uplink between data-center switches. A QSFP DAC can also be used if the switches are close.

(c) Plenum-rated cable – required for installation in air-return spaces above a drop ceiling.

(d) Single-mode fiber optic cable with matching SFP transceivers and LC or SC connectors – suitable for a 2 km link between two buildings.

(e) Coaxial cable (RG-6) with an F-type connector – used for a cable-modem Internet connection.

(f) Cat 6 UTP Ethernet cable with RJ-45 connectors – suitable for a 60 m connection to a desk, within the 100 m copper Ethernet limit.






