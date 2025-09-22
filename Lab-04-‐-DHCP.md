# Trouble shooting
<img width="577" height="125" alt="image" src="https://github.com/user-attachments/assets/2ab5c6e1-a6b5-46c3-a003-e4a287a1e6af" />
<img width="760" height="157" alt="image" src="https://github.com/user-attachments/assets/f9fb9c38-4853-47c8-bb55-85eac2a6a2e9" />

The main issue I ran into in the lab is shown above. After typing the config out in Vim multiple times I kept getting this error and spent way too long trying to figure out what was wrong. I hadnt notices the extra curly bracket at the bottom of the screen shot. When writing configs syntax is extremely important.


The other difficult part of this was the fact that I had a had time figuring out how to control everything while in Vim 


TO EXIT AND SAVE: escape to go back to normal mode > :wq




# Extra research


# DHCP, DORA, and DNS — Simple Overview

##  DORA Process (DHCP Steps)

**DORA** stands for:

| Step | Message        | Meaning                                     |
|------|----------------|---------------------------------------------|
| D    | **Discover**   | Client: "Any DHCP servers out there?"       |
| O    | **Offer**      | Server: "Here’s an IP address for you."     |
| R    | **Request**    | Client: "I’ll take that IP, please!"        |
| A    | **Acknowledge**| Server: "It’s yours, go ahead and use it."  |

**In Wireshark**, you'll see:
1. `DHCP Discover` (from client → broadcast)
2. `DHCP Offer` (from server → client)
3. `DHCP Request` (from client → server)
4. `DHCP ACK` (from server → client)

> Protocol: UDP  
> Ports: 67 (server), 68 (client)

---

##  DHCP + DNS: How They Work Together

- **DHCP assigns IP addresses**.
- **DNS translates names (like google.com) to IP addresses**.
- DHCP gives clients the address of the DNS server using **Option 6**.

###  DHCP Options Related to DNS

| Option | Name              | Description                                       |
|--------|-------------------|---------------------------------------------------|
| 6      | Domain Name Server| Tells the client which DNS server to use         |
| 15     | Domain Name       | Default domain name to search (e.g., `local`)    |
| 81     | Client FQDN       | Client name for updating DNS records dynamically |

---

##  DHCP + DNS in Real Networks

- In some networks, **DHCP and DNS work together**.
- DHCP can **auto-update DNS records** when a client joins the network.
- This is called **Dynamic DNS (DDNS)**.
- Allows clients to be reachable by name (e.g., `laptop123.company.local`).

---

##  Wireshark View

You’ll typically see this flow:

1. **DHCP DORA Process** (4 steps)
2. **DNS Request** (usually on UDP port 53)

---

##  Summary

- DHCP uses the **DORA process**

