# my understanding
1. HTTP uses TCP/UDP protocol which under the hood uses Berkley Sockets which comes in 2 modes 
    - Network Socket which can be on different machine connected via eth0 cable(usually higher latency then Unix domain socket) or can be on same machine as well
    - Unix domain Socket must be on same machine connected by a filesystem node, here communication happens directly at kernel level.
        - Data is transferred from senders user space buffer to receivers user space buffer.

# doubts
1. What is Ordered byte stream  and Discrete Byte Datagrams?
    - Ordered byte stream is for TCP connection - SOCK_STREAM
    - Discrete Byte Datagrams is for UDP connection - SOCK_DGRAM

2. Difference between TCP and UDP?
    - TCP and UDP both are over the network protocols  
    - TCP uses 3 way handshake and UDP doesn't need any handshake, its connection less
    - TCP guarantees data tranfarebality by acknowledgement after transferring data where as UDP doesn't guarantees  data tranfarebality 
    - TCP guarantees data ordering by stamping 32 bit sequence number allowing receiver's kernel to buffer out of order segment and resemble them into exact stream  order before waking up where as UDP doesn't,UDP sends packet independently across network.

3. what is file descriptor and kernel here ?
    - Kernel is a program that manages the how user space interacts with the hardware,its an abstraction layer on top of hardware
    - File descriptor is a lookup table maintained at kernel space for each process
4. so can i say kernel is basically a Operating system and kernel space is also known as ring 0 and user space is also known ring 3?
    - OS not just Kernel, kernel is core component of OS, which helps to communicate with hardware and manage resources, OS is Kernel space + User space + System libraries + SHELL +  other utilities functions or programs, e.g Linux,UNIX is Kernel,Where as Ubuntu,Debian are OS
    - yes Kernel space = Ring 0 and User Space = Ring 3.
5. is kernel is a software written in C?
    - yes mostly in c (90-95 percent but also in some part in assembly and Modern or new Kernel in Rust also)
6. When 2 processes are running on same OS kernel ? how do they communicate using Unix Domain Socket?
    - yes then CAN but usually the communicate via kernel which manages this Unix Domain Socket
7. What is TCP/IP stack?
    - TCP/IP stack is collection of networking protocol and mechanism that allows applications to communicate on different machine and on same machine as well.
    - TCP/IP has 4 layers Application Layer (HTTP,HTTPS,GRPC,DNS,SSH,SMTP,etc)(Data),Transport Layer(Segment)(TCP or UDP),(Packet)Internet Layer(IP,ICMP),Network Access Link (Frame and bits)(Ethernet or Wifi)
8. can i say Berkeley Socket API is just library written and used in c programming ? in the same way we also have request library in python?
    - Berkeley Socket API is API/Interface provided by OS not is not simply a C Library.

why on Unix domain socket, socket is binds to file system path? and what is this file system?
What is this user space buffer and kernel space buffer?
What all steps are there in the Network socket like ip routing,TCP headers check, checksum,packet segmentation,etc?
user space and kernel space can only communicate via system calls? 
what all system calls are there and are they divided based on resource like certain system calls are associated with network,some with memory,some with disk,etc?



# what is page tables,process descriptors,file descriptors,socket buffers,etc ?
# understand CPU scheduling, virtual memory (MMU/page tables), hardware interrupts, device drivers, filesystems, and the TCP/IP network stack.
# understand synchronization mechanisms like semaphores or mutexes
# understand Race conditions,Deadlocks and starvation,Data inconsistency
