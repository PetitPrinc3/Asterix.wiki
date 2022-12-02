## Summary :

**[Introduction](https://github.com/PetitPrinc3/Asterix/wiki/Introduction)**  

**[1. Presentation](https://github.com/PetitPrinc3/Asterix/wiki/1.-Presentation)**
- [1.1 Definitions](https://github.com/PetitPrinc3/Asterix/wiki/1.-Presentation#11-definitions)
- [1.2 Introduction to the USB protocol](https://github.com/PetitPrinc3/Asterix/wiki/1.-Presentation#12-introduction-to-the-usb-protocol)
  - [1.2.1 Examples of attack vectors](https://github.com/PetitPrinc3/Asterix/wiki/1.-Presentation#121-examples-of-attack-vectors)
- [1.3 State of the Art](https://github.com/PetitPrinc3/Asterix/wiki/1.-Presentation#13-state-of-the-art)
- [1.4 Specifications](https://github.com/PetitPrinc3/Asterix/wiki/1.-Presentation#14-specifications)
- [1.5 Existing solutions](https://github.com/PetitPrinc3/Asterix/wiki/1.-Presentation#15-existing-solutions)
- [1.6 Our solution](https://github.com/PetitPrinc3/Asterix/wiki/1.-Presentation#16-our-solution)
   - [1.6.1 Hardware](https://github.com/PetitPrinc3/Asterix/wiki/1.-Presentation#161-hardware)
   - [1.6.2 Architecture overview](https://github.com/PetitPrinc3/Asterix/wiki/1.-Presentation#162-architecture-overview)
   - [1.6.3 Operating principle](https://github.com/PetitPrinc3/Asterix/wiki/1.-Presentation#163-operating-principle)
   - [1.6.4 Software](https://github.com/PetitPrinc3/Asterix/wiki/1.-Presentation#164-software)

**[2. Implementation](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation)**
- [2.1 The Frontend](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#21-The-Frontend)
  - [2.1.1 Securing USB devices access](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#211-Securing-USB-device-access)
  - [2.1.2 Accessing USB storage](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#212-Accessing-USB-storage)
  - [2.1.3 The data extraction process](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#213-The-data-extraction-process)
    - [2.1.3.1 Usage](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#2131-Usage)
    - [2.1.3.2 Supported file formats](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#2132-Supported-file-formats)
    - [2.1.3.3 Software overview](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#2133-Software-overview)
    - [2.1.3.4 Proof of concept](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#2134-Proof-of-concept)
- [2.2 The Analysis Center](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#22-The-Analysis-Center)
  - [2.2.1 Introduction to instruction set architecture (ISA)](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#221-Introduction-to-instruction-set-architecture-ISA)
  - [2.2.2 Chossing the virtualization method](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#222-Choosing-the-virtualization-method)
  - [2.2.3 Virtualizing a Microsoft Windows environment](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#223-Virtualizing-a-Microsoft-Windows-environment)
  - [2.2.4 Communicating with the Virtual Machine](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#224-Communicating-with-the-Virtual-Machine)
  - [2.2.5 Choosing Anti-Virus analysis solutions](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#225-Choosing-Anti-Virus-solutions)
  - [2.2.6 Anti-Virus analysis](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#226-Anti-Virus-analysis)
    - [2.2.6.1 Usage](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#2261-Usage)
    - [2.2.6.2 Software overview](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#2262-Software-overview)
    - [2.2.6.3 Proof of concept](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#2263-Proof-of-concept)
- [2.3 The Backend](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#23-The-Backend)
  - [2.3.1 Securing USB device access](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#231-Securing-USB-device-access)
  - [2.3.2 Accessing USB storage](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#232-Accessing-USB-storage)
- [2.4 The Brain](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#24-The-Brain)
  - [2.4.1 Executing commands in other containers](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#241-Executing-commands-in-other-containers)
  - [2.4.2 Interacting with the VM](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#242-Interacting-with-the-VM)
- [2.5 The Host](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#25-The-Host)
  - [2.5.1 Securing USB ports](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#251-Securing-USB-ports)
    - [2.5.1.1 UDEV rules](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#2511-UDEV-rules)
    - [2.5.1.2 Systemd mounting services](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#2512-Systemd-mounting-services)
    - [2.5.1.3 Mounting BASH scripts](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#2513-Mounting-BASH-scripts)
  - [2.5.2 Main software](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#252-Main-software)
    - [2.5.2.1 Sudoers](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#2521-Sudoers)
  - [2.5.3 Administration](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#253-Administration)
  - [2.5.4 System hardening](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#254-System-hardening)
    - [2.5.4.1 Component isolation](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#2541-Component-isolation)
    - [2.5.4.2 Principle of Least Privilege (PoLP)](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#2542-Principle-of-Least-Privilege-PoLP)
    - [2.5.4.3 Imposing software limitations](https://github.com/PetitPrinc3/Asterix/wiki/2.-Implementation#2543-Imposing-software-limitations)
  

**[3. Overview](https://github.com/PetitPrinc3/Asterix/wiki/3.-Overview)**
- [3.1 Actual system overview](https://github.com/PetitPrinc3/Asterix/wiki/3.-Overview#31-Actual-system-overview)
- [3.2 Solution compliance](https://github.com/PetitPrinc3/Asterix/wiki/3.-Overview#32-Solution-compliance)
- [3.3 Benchmarking the process](https://github.com/PetitPrinc3/Asterix/wiki/3.-Overview#33-Benchmarking-the-process)
- [3.4 Discussion](https://github.com/PetitPrinc3/Asterix/wiki/3.-Overview#34-Discussion)
- [3.5 Future work](https://github.com/PetitPrinc3/Asterix/wiki/3.-Overview#35-Future-work)

**[Conclusion](https://github.com/PetitPrinc3/Asterix/wiki/Conclusion)**

**[Reference](https://github.com/PetitPrinc3/Asterix/wiki/Bibliography)**

**[List of acronyms](https://github.com/PetitPrinc3/Asterix/wiki/Acronyms)**

## Analysis Center
- [Configuration Example](https://github.com/PetitPrinc3/Asterix/wiki/Analysis-Center)