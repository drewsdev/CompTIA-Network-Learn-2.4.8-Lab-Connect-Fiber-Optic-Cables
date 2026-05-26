# CompTIA-Network-Learn-2.4.8-Lab-Connect-Fiber-Optic-Cables
## CompTIA CertMaster Learn v9.1

In this lab, your task is to:

* Connect the CorpiSCSI server to the Cisco switch using the appropriate fiber optic cable.  
  * When connecting the server, use the color coding on the end of the fiber optic cable to identify the TX and RX connection ends.  
    * Connector A (red) is TX.  
    * Connector B (black) is RX.  
* Remove the server's previous Ethernet network connection and place the Ethernet cable on the Shelf.  
* Verify that the server is connected to the network through the fiber optic connection.

![Front](/Screenshot_1.png)
![Back](/Screenshot_2.png)

Explanation
To determine which network components to use, examine the ports on the switch and the CorpiSCSI server.

* The SFP module installed in the switch uses LC connectors.  
![SFP Front](/sfp-front.jpg)
* The fiber optic NIC installed in the CorpiSCSI server uses ST connectors.  
![Server Back](/fb_sttxjk.jpg)
The ST to LC fiber cable is the only cable that can be used to connect the switch and the server.

* LC connectors have two connectors linked together. LC connectors can only be inserted one way.  
![LC Top](fiber-lc-top.jpg)

* ST connectors twist on using a BNC connector. An ST cable has two color-coded ST connectors. They have one for transmit (Tx) and one for receive (Rx).  
![ST Red](/fiber-st-red.jpg)
![ST Black](/fiber-st-black.jpg)

Complete this lab as follows:

1. Connect the fiber ST to LC cable to the SFP port.  
 a. Under Shelf, expand Cables.  
 b. Drag the Cable, Fiber, ST to LC cable to the SFP 1 LC port on the switch.  
 c. In the Select Connector window, select the Connector, Fiber, Duplex LC, Multi-mode, Male.  
2. Connect the fiber ST to LC cable to the TX and RX ports.  
 a. Above the rack, select Back to switch to the back view.  
 b. From the Selected Component pane:  
   * Drag the ST Connector (A) to the TX port on the CorpiSCSI server (the bottom server).  
   * Drag the ST Connector (B) to the RX port on the CorpiSCSI server.  
3. Disconnect the Cat6a RJ45 cable from the CorpiSCSI server and switch.  
 a. Drag the RJ45 connector from the back of the server to the Shelf.  
 b. Above the rack, select Front to view the front of the rack.  
 c. Drag the highlighted RJ45 connector from the switch to the Shelf.  
4. Verify that the CorpiSCSI server is connected to the network.  
 a. On the CorpiSCSI's monitor, select Click to view Windows Server 2019.  
 b. Right-click Start and select Settings.  
 c. Select Network & Internet.  
 d. Verify that Ethernet 3 is connected to CorpNet.local.
