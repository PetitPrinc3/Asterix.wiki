## Summary :

**[Introduction](https://github.com/G4vr0ch3/Asterix/wiki/Introduction)**  

**[1. Presentation](https://github.com/G4vr0ch3/Asterix/wiki/1.-Presentation)**
- [1.1 Definitions](https://github.com/G4vr0ch3/Asterix/wiki/1.-Presentation#11-definitions)
- [1.2 Introduction to the USB protocol](https://github.com/G4vr0ch3/Asterix/wiki/1.-Presentation#12-introduction-to-the-usb-protocol)
  - [1.2.1 Examples of attack vectors](https://github.com/G4vr0ch3/Asterix/wiki/1.-Presentation#121-examples-of-attack-vectors)
- [1.3 State of the Art](https://github.com/G4vr0ch3/Asterix/wiki/1.-Presentation#13-state-of-the-art)
- [1.4 Specifications](https://github.com/G4vr0ch3/Asterix/wiki/1.-Presentation#14-specifications)
- [1.5 Existing solutions](https://github.com/G4vr0ch3/Asterix/wiki/1.-Presentation#15-existing-solutions)
- [1.6 Our solution](https://github.com/G4vr0ch3/Asterix/wiki/1.-Presentation#16-our-solution)
   - [1.6.1 Hardware](https://github.com/G4vr0ch3/Asterix/wiki/1.-Presentation#161-hardware)
   - [1.6.2 Architecture overview](https://github.com/G4vr0ch3/Asterix/wiki/1.-Presentation#162-architecture-overview)
   - [1.6.3 Operating principle](https://github.com/G4vr0ch3/Asterix/wiki/1.-Presentation#163-operating-principle)
   - [1.6.4 Software](https://github.com/G4vr0ch3/Asterix/wiki/1.-Presentation#164-software)

**2. Implementation**
- 2.1 The Frontend
  - 2.1.1 Securing USB devices access
  - 2.1.2 Accessing USB storage
  - 2.1.3 The data extraction process
    - 2.1.3.1 Usage
    - 2.1.3.2 Supported file formats
    - 2.1.3.3 Software overview
    - 2.1.3.4 Proof of concept
- 2.2 The Analysis Center
  - 2.2.1 Introduction to instruction set architecture (ISA)
  - 2.2.2 Chossing the virtualization method
  - 2.2.3 Virtualizing a Microsoft Windows environment
  - 2.2.4 Communicating with the Virtual Machine
  - 2.2.5 Choosing Anti-Virus analysis solutions
  - 2.2.6 Anti-Virus analysis
    - 2.2.6.1 Usage
    - 2.2.6.2 Software overview
    - 2.2.6.3 Proof of concept
- 2.3 The Backend
  - 2.3.1 Securing USB device access
  - 2.3.2 Accessing USB storage
- 2.4 The Brain
  - 2.4.1 Executing commands in other containers
  - 2.4.2 Interacting with the VM
- 2.5 The Host
  - 2.5.1 Securing USB ports
    - 2.5.1.1 UDEV rules
    - 2.5.1.2 Systemd mounting services
    - Mounting BASH scripts
  - 2.5.2 Main software
    - 2.5.2.1 Sudoers
  - 2.5.3 Administration
  - 2.5.4 System hardening
    - 2.5.4.1 Component isolation
    - 2.5.4.2 Principle of Least Privilege (PoLP)
    - 2.5.4.3 Imposing software limitations
  

**3. Overview**
- 3.1 Actual system overview
- 3.2 Solution compliance
- 3.3 Benchmarking the process
- 3.4 Discussion
- 3.5 Future work

**Conclusion**

**Reference**

**List of acronyms**

## Analysis Center
- [Configuration Example](https://github.com/G4vr0ch3/Asterix/wiki/Analysis-Center)