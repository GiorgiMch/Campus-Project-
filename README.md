Designed and implemented a campus-style enterprise network simulating real-world infrastructure across offices, classrooms, and server environments.

The network is segmented using VLANs to separate departments and improve security and performance. 
Inter-VLAN communication is handled through multilayer switching, while OSPF is used for dynamic routing across the network.

A dedicated DMZ (Demilitarized Zone) hosts public-facing services including Web, Email, and FTP servers, 
isolating them from the internal network for enhanced security. Inside the private network, 
core services such as DNS, DHCP, and an internal web server are deployed to support users and internal operations.

Additional features include:
• SSH for secure remote management
• Syslog for centralized logging
• NTP for time synchronization
• ACLs to control and filter traffic between network segments

The network is connected to multiple ISPs to ensure reliable internet access and redundancy.

This project demonstrates hands-on experience with enterprise network design, security segmentation (DMZ), routing, switching, and infrastructure services.
