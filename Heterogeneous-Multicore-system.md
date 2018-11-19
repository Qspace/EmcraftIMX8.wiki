# **Resource Domain Controller**

BOARD_RdcInit

RDC supports flexible configuration on IP’s access
permission, each individual IP can, for example, be configured as A-core only or M-core
only. RDC also supports multiple regions with flexible access permission control for each
memory space

![](blob:https://medium.com/17cd4089-0907-4d42-963d-b5cb593836ae)

Resource domain subsystem has the following features:
• Assignment of cores, bus masters, peripherals, and memory regions to a resource
domain

• Fixed memory resolution of 128 Bytes for small address spaces and 4 KB for large
address spaces

• Four resource domain identifiers

• Memory read/write access controls for each resource domain and region

• Optional semaphore-based, hardware-enforced exclusive access of shared peripherals
to a resource domain

• Prioritized access permissions for overlapping memory regions

• Automatic restoration of resource domain access permissions to memory regions in
the power-down domain


RDC provides semaphore mechanism for safe sharing and isolate resource

Configuration software assigns one of four resource domain identifiers to each core and bus master, and
allocates each memory region and peripheral to one or more resource domains.