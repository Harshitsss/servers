# 🚀 Server Configuration Project (DHCP, HTTP, DNS)

This project demonstrates a basic network server setup in **Cisco Packet Tracer** that includes the configuration of:

- 🔁 **DHCP Server** – for automatic IP address assignment
- 🌐 **HTTP Server** – for hosting and serving web content
- 🌎 **DNS Server** – for resolving domain names to IP addresses

## 📁 Project Overview

The goal of this project is to simulate a real-world server environment using Cisco Packet Tracer. The network allows PCs to receive IP addresses via DHCP, access a hosted website through HTTP, and resolve domain names using DNS.

## 🧱 Network Components

- 🖥️ 3 PCs
- 🧩 1 Switch
- 📡 1 Router
- 🖧 1 Server (configured with DHCP, HTTP, and DNS roles)

## 🛠️ Services Configured

### 1. DHCP Server
- **Function**: Assigns dynamic IP addresses to clients.
- **Pool Configuration**:
  - Default Gateway: `192.168.1.1`
  - Subnet Mask: `255.255.255.0`
  - IP Range: `192.168.1.100 - 192.168.1.200`

### 2. HTTP Server
- **Function**: Hosts a basic HTML website accessible from all PCs.
- **Test URL**: `http://192.168.1.2` or `http://yourdomain.com` (if DNS is configured)

### 3. DNS Server
- **Function**: Resolves domain names to IP addresses.
- **Example Entry**:
  - Domain: `yourdomain.com`
  - IP: `192.168.1.2` (Server IP)

## 🔌 Connectivity

- All PCs are connected to the switch.
- The switch connects to the server and router.
- The router provides gateway access and DHCP relay (if needed).

## ✅ Testing

After configuration:
- PCs should receive IPs automatically via DHCP.
- Opening a browser and entering the domain name should resolve via DNS and load the website via HTTP.

## 📸 Screenshots

_Add screenshots here if available to show your Packet Tracer topology and configurations._

## 📂 Files

- `.pkt` file: Contains the Cisco Packet Tracer project.
- `README.md`: This file.

## 🧠 Learning Outcomes

- Understanding of DHCP address allocation.
- Web hosting basics using an HTTP server.
- Domain resolution using DNS server.
- Network topology design and configuration in Cisco Packet Tracer.

## 📌 Author

**Harshit Gujjar**  
📧 06harshit7230@gmail.com  
🌐 [GitHub Profile](https://github.com/Harshitsss)

---

Feel free to contribute or fork this project if you're working on similar network server configurations!
