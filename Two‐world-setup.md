## Hardware Setup
In order for us to emulate an end-to-end connection up in space, we decided upon a setup that involves five Raspberry Pi 5's, and two network switches. Each switch symbolizes a planet's network and will connect to three Pi's each. Two Pi's will be used to replicate a client node and a gateway node. One Pi will connect to both switches and act as a DTN relay node so that users can send emails from one planet to another.

All Pi's will be connected to a USB-C power supply. The four non-relay node Pi's will have one ethernet cable connected to their respective switch. The relay node Pi will utilize two USB to ethernet adapters so that it can be connected to both switches. In order for us to access the GUI of these Pi's, we have two options. We can use a setup where we connect the Pi to a keyboard and mouse and a monitor using a micro-HDMI. We can also simply SSH into a Pi using Window's remote desktop feature.

## Software

## DNS Records

## Test Results
We ran 3 different latency tests on the connections between the Earth node (EN) and the Earth Gateway node (EGw), the EGw and the Mars Gateway node (MGw), and finally the MGw and the Mars node (MN). The results are as follows:

EN <--> EGw:

EGw <--> MGw:

MGw <-->MN: