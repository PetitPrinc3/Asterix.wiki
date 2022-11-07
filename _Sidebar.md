## Summary :

**Introduction**  

**1. Presentation**
- 1.1 Definitions
- 1.2 State of the Art
- 1.3 Specifications
- 1.4 Existing solutions
- 1.5 Our solution
   - 1.5.1 Hardware
   - 1.5.2 Architecture overview
   - 1.5.3 Operating principle
   - 1.5.4 Software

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
- Configuration Example