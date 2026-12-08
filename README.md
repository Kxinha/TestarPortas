# TestarPortas (TCP listener)

> **Archived:** kept for reference, no longer maintained.

Checks whether a port is reachable from outside. It opens a `ServerSocket` on the port you choose and waits for a connection, which makes it easy to test port forwarding, NAT and firewall rules, and to tell whether a problem is on the ISP side or in your own equipment.

Ports below 1024 are not supported, since they are reserved for system services.

**Requirements** 🟩

Java JDK 21 or newer: https://www.oracle.com/java/technologies/downloads/

**Running** 🟩

Install the JDK, extract the .zip and run `TestarPortas.jar`.

It is shipped only as a `.jar` on purpose: a native `.exe` that opens network ports tends to be flagged by antivirus software, while the JVM keeps it sandboxed.

Contact: Gabriel Marques Ferrarezi — [LinkedIn](https://www.linkedin.com/in/gabriel-marques-ferrarezi-8a0913190/)
