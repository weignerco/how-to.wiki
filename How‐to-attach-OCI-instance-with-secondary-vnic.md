Oracle Documentation:
[Linux/Windows: Configuring the OS for secondary VNICs](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/managingVNICs.htm#Linux)

***


1. SSH into the Linux VM instance
2. Download the VNIC config script (from within the instance)

> `$ curl -O https://docs.oracle.com/en-us/iaas/Content/Resources/Assets/secondary_vnic_all_configure.sh`

3. Perform these steps on the Linux VM instance

> `$ chmod +x secondary_vnic_all_configure.sh`<br>
> `$ sudo ./secondary_vnic_all_configure.sh -c`<br>
> `$ ip -br -c addr show`

Watch the full steps from this YouTube video: [Using Secondary VNIC on Compute VM](https://www.youtube.com/watch?v=ndBgqok1grk)> 