# VPN Tunnel

## What is a site-to-site VPN ?

A site-to-site virtual private network (VPN) is a connection between two or more networks, such as a corporate network and a branch office network. Many organizations use site-to-site VPNs to leverage an internet connection for private traffic as an alternative to using private MPLS circuits.

Site-to-site VPNs are frequently used by companies with multiple offices in different geographic locations that need to access and use the corporate network on an ongoing basis. With a site-to-site VPN, a company can securely connect its corporate network with its remote offices to communicate and share resources with them as a single network.

![](imgs/arch.png "SITE-to Site VPN") 


### Site-to-site vs Remote access VPN

Site-to-site VPNs and remote access VPNs may sound similar, but they serve entirely different purposes.

- A site-to-site VPN is a permanent connection designed to function as an encrypted link between offices (i.e., “sites”). This is typically set up as an IPsec network connection between networking equipment.
- A remote access VPN is a temporary connection between users and headquarters, typically used for access to data center applications. This connection could use IPsec, but it is also common to use an SSL VPN to set up a connection between a user’s endpoint and a VPN gateway.


## Things I want to know more about

What is the best option of VPN (encryption and authenctication algorithms) to implement in a company?