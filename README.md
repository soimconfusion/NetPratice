*This project has been created as part of the 42 curriculum by anferrei.*

---

## Description

**NetPractice** is a project from the 42 curriculum focused on understanding the fundamentals of computer networking.

Each level presents a misconfigured network diagram, and the objective is to fix it so that all devices can communicate properly.

The goal is to solve network configuration problems by correctly assigning:

* IP addresses
* Subnet masks
* Default gateways
* Routing paths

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

This opens the interface in your browser or open your browser and navigate to the address displayed in the terminal.

---

### Modes:

* **Training mode** → solve all levels (1 → 10)
* **Evaluation mode** → random levels for peer evaluation

---

### Each Level:

Top of the interface:

* **Objectives** -> what must be achieved
* [Check again] -> validates your solution
* [Get my config] -> exports your configuration (**for submission**)

Bottom right:

* Logs showing packet flow and errors (IP, gateway, etc.)

---

### Submission

* Submit **10 configuration files (one per level)**
* Place them **at the repository root**

---

## Resources

### Concepts studied

* TCP/IP addressing
* Subnet masks
* Default gateways
* Routing tables
* Routers and switches
* OSI layers

---

### Learning materials

"Subnet Mask - Explained" (**IP adress: Network ID + Host ID**, efficiency of subnetting, **CIDR** Notation)
* https://www.youtube.com/watch?v=s_Ntt6eTn94

"Binary - ikili Sayı Sistemi," (Binary number system and logic, **conversion of binary to decimal system**)
* https://www.youtube.com/watch?v=1fTdar_GL9A

"Routing Table Explained" (types of routes, **"Next Hop", LPM (Longest prefix match)**)
* https://www.youtube.com/watch?v=uKiM9-tGuc4

Resume of concepts + Pratical guide on each level
* https://github.com/caroldaniel/42sp-cursus-netpractice

---

### AI usage

AI was used to:

* clarify networking concepts (private IPS can't connect to Internet)
* understand interface errors (rephrase the logs messages)
* improve the structure of this README
