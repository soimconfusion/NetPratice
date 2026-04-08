 *This project has been created as part of the 42 curriculum by anferrei.* 

---

## Description

**NetPractice** is a 42 curriculum project focused on understanding the fundamentals of computer networking through hands-on problem solving.

The project consists of 10 progressively harder levels, each presenting a broken network diagram. The task is to diagnose the misconfiguration and

--- 

## Instructions

### Running the interface

1. Download `net_practice.1.9.tgz` from the project page
2. Extract the archive:

   ```bash
   tar -xvf net_practice.1.9.tgz
   ```
3. Navigate into the folder:

   ```bash
   cd net_practice
   ```
4. Run:

   ```bash
   ./run.sh
   ```

This opens the interface in your browser or open your browser of choice and navigate to the address displayed in the terminal.

---
### Modes:

* **Training mode** ->solve all 10 levels, in order (1 -> 10)
* **Evaluation mode** -> 3 Random levels used during peer evaluation (also can be used to train for the evaluation)

---

### Each Level:

**Top of the interface:**
* Objectives -> what the network must achieve
* [Check again] -> validates your solution for configuration
* [Get my config] -> exports your configuration (**rquires for submission**)

**Bottom right:**
* Logs showing packet routing results and errors (wrong IP, unreachablegateway, etc.)

---

### Submission

* Submit **10 configuration files (one per level)**, export using [Get my config]
* Place all files **at the repository root**
* Files names are the ones generated automatically by the interface + this README.md 

---

## Resources

### Concepts studied

* **TCP/IP addressing:** How devices are identified ona network
* **Subnet masks:** Defining wich part of an IP ist the network vs the host
* **Default gateways:** Allowed hosts to send traffic outside of their local subnet
* **Routing tables:** Tell routers where to send the packets based on the given destination
* **Routers and switches:** Routers operate at Layer 3(IP) while switches operate on Layer 2 (MAC)
* **OSI model:** Framework for understandin network layes 

---

### Learning materials

**Subnet Mask - Explained**: Network ID vs Host ID, subnetting efficiency, CIDR Notation
* https://www.youtube.com/watch?v=s_Ntt6eTn94

**Binary - ikili Sayı Sistem**: - Binary logic and binary to decimal conversion (essential for subnetting)
* https://www.youtube.com/watch?v=1fTdar_GL9A

**Routing Table Explained**: Types of routes, "Next Hop" concept, Longest prefix match (LPM)
* https://www.youtube.com/watch?v=uKiM9-tGuc4

**42sp-cursus-netpractice**: Resume of concepts + practical walktrough of each level
* https://github.com/caroldaniel/42sp-cursus-netpractice

---

### AI usage

AI was used to:

* clarify networking concepts (private IPS can't connect to Internet)
* understand interface errors (rephrase the logs outputs)
* improve the structure of this README
