# NAT
NAT stands for Network Address Translation. It is a mechanism used in computer networking to allow devices on a private network to communicate with devices on the public internet using a single public IP address.

When a device on a private network sends a request to a device on the internet, the NAT device translates the private IP address of the requesting device into the public IP address of the NAT device. The NAT device then forwards the request to the internet.

When a response is received from the internet, the NAT device checks its translation table to find the private IP address of the device that initiated the request and translates the public IP address of the NAT device back into the private IP address of the requesting device. The response is then forwarded to the appropriate device on the private network.

NAT can also be used to allow multiple devices on a private network to share a single public IP address. This is done by assigning each device a unique private IP address and using port numbers to differentiate between different applications or services on each device. The NAT device then maps each private IP address and port number combination to a unique public IP address and port number, allowing multiple devices to communicate with the internet using a single public IP address


![](imgs/nat_arch.png "NAT") 

## What is 1:1 NAT

1:1 NAT (One-to-One NAT) is a network address translation technique used to map a single public IP address to a single private IP address. In other words, it allows one device on a private network to have a dedicated public IP address for communication with the internet.

In a 1:1 NAT configuration, the NAT device maps a public IP address to a private IP address on a one-to-one basis. This means that every private IP address on the network can have its own unique public IP address.

1:1 NAT is commonly used in scenarios where a device on a private network needs to have a direct connection to the internet, such as a server that needs to be accessible from the internet. By assigning a dedicated public IP address to the device, it can be reached directly from the internet without any translation or filtering by the NAT device.

One thing to note is that 1:1 NAT can consume a limited number of public IP addresses. Therefore, it is not recommended to use 1:1 NAT for every device on a network unless a large number of public IP addresses are available.

## Things I want to know more about

- Know better how to trobleshooting NAT problems