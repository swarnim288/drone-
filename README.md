# BITS Robocon Autodrone

Autonomous flight software based Quadcopters based on ROS2 Humble

## DDS Standard Operating Procedure

The default middleware that ROS 2 uses for communication is DDS. In DDS, the primary mechanism for having different logical networks share a physical network is known as the Domain ID. ROS 2 nodes on the same domain can freely discover and send messages to each other, while ROS 2 nodes on different domains cannot. All ROS 2 nodes use domain ID 0 by default. To avoid interference between different groups of computers running ROS 2 on the same network, a different domain ID should be set for each group.

* export your domain ID variable using 
` $ export ROS_DOMAIN_ID=<enter id number>`

* Ensure both hosts are connected to the same network.

* If everything works correctly you should be easily able to subscribe and publish to topics across all your hosts on the same network and with the same ros domain ID.

### Troubleshooting

* Disable firewall using `$ sudo ufw disable` (might need to restart system).
* Ensure the local host only variable is not set.
* Check open ports associated with your processes using `$ sudo lsof -i -P -n`.
* Sample talker script `$ ros2 run demo_nodes_py talker`
* Sample listener script `$ ros2 run demo_nodes_py listener`
* Check active UDP ports using [this](https://docs.ros.org/en/foxy/Concepts/About-Domain-ID.html#domain-id-to-udp-port-calculator) calculator. Also use wireshark to debug if all else fails to trace packet captures. 





