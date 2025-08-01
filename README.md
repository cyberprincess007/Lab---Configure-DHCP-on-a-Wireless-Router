# Lab---Configure-DHCP-on-a-Wireless-Router
In this lab, I connected three PCs to a wireless router and set the router to give out IP addresses automatically using DHCP. I changed the router’s IP address and adjusted the DHCP range so all devices got addresses in the same network. After enabling DHCP on each PC, I confirmed they could communicate with the router and with each other.

## Objective
- Connect three PCs to a wireless router.
- Change the router’s DHCP settings to a specific network range.
- Configure the PCs to automatically obtain IP addresses via DHCP.

## Tools Used
- Cisco Packet Tracer (latest version)
- Wireless router
- Three generic PCs
- Ethernet straight-through cables

## Summary of Tasks
1. **Set Up the Network Topology**
   - Added three generic PCs to the workspace.
   - Connected each PC to an Ethernet port on the wireless router using straight-through cables.
   - Waited for amber link lights to turn green.

2. **Observe Default DHCP Settings**
   - On **PC0**:
     - Opened **Desktop → IP Configuration** and selected **DHCP** to receive an IP address from the router.
     - Recorded the default gateway address.
   - Accessed the router’s Basic Setup page via web browser using:
     ```
     Username: admin
     Password: admin
     ```
   - Reviewed default IP address and DHCP range.

3. **Change the Router’s IP Address**
   - Changed **Router IP** to `192.168.5.1`.
   - Saved settings (web page displayed error due to IP change).
   - Renewed DHCP lease on **PC0** to get a new address in the `192.168.5.x` range.

4. **Modify DHCP Range**
   - Accessed the router again via `192.168.5.1`.
   - Changed:
     - **Starting IP Address**: `192.168.5.126`
     - **Maximum Number of Users**: `75`
   - Saved settings.
   - Renewed DHCP lease on **PC0** to receive a new IP in updated range.

5. **Enable DHCP on Remaining PCs**
   - On **PC1** and **PC2**:
     - Enabled **DHCP** in IP Configuration to receive addresses in `192.168.5.x` range.

6. **Verify Connectivity**
   - From **PC2**, verified IP configuration via `ipconfig`.
   - Tested connectivity by pinging:
     - `192.168.5.1` (wireless router)
     - `192.168.5.126` (PC0)
     - `192.168.5.127` (PC1)
   - All pings were successful.

## Outcome
- Successfully connected three PCs to a wireless router.
- Changed the router’s IP address and DHCP range.
- Configured all PCs to obtain IP addresses automatically.
- Verified full connectivity between all devices.

## Skills Demonstrated
- Basic LAN topology creation in Packet Tracer.
- Router IP and DHCP configuration.
- Renewing DHCP leases on end devices.
- Verifying connectivity using `ping`.
- Understanding DHCP scope settings.

## Notes
- Changing the router IP address disconnects the current web interface session until the new address is used.
- The DHCP range must match the router’s subnet for proper client address assignment.
