# Lab 15 – Troubleshooting DHCP and APIPA in Windows

In Server Academy’s “Why your PC says No Internet” simulation, two Windows PCs had self-assigned IPv4 addresses. I traced the problem to the router’s disabled DHCP server and verified that PC1 received a lease after I turned it back on.

## Identify the symptom

I ran `ipconfig` on PC1. Windows showed **169.254.0.2** with a **255.255.0.0** subnet mask and a blank default gateway. This was an Automatic Private IP Addressing (APIPA) address. PC1 had no default route through its Ethernet adapter to reach the internet.

<img width="1066" height="799" alt="image" src="https://github.com/user-attachments/assets/9b42b621-a7ff-49eb-9474-e2b890056ddf" />

## Test whether PC1 can obtain a lease

I checked `ipconfig /all` on both PCs. Each showed **DHCP Enabled: Yes**, meaning each adapter was configured to request an address. PC1 also listed no DNS servers.

I ran `ipconfig /renew` on PC1. Windows reported that it could not contact the DHCP server. PC1 kept **169.254.0.2** and the gateway remained blank.

The failed renewal showed that PC1 could not obtain a lease at that moment. Because both PCs had the same symptom, I checked the router they shared before changing either adapter.

<img width="1007" height="439" alt="image" src="https://github.com/user-attachments/assets/e9d34583-f457-4adb-b7c9-2511e701863a" />

## Restore DHCP on the router

I opened **LAN & DHCP** on the home router at **192.168.1.1**. The router’s DHCP server was off. I enabled **Hand out addresses (DHCP)** and saved the settings.

The saved configuration shows a **192.168.1.0/24** network, a pool from **192.168.1.100** through **192.168.1.101** and a **24-hour** lease. The router listed zero leases immediately after the change.

The pool could serve two clients at once. If a third device needed a lease, I would check the lease table and available addresses before expanding the pool.

<img width="1329" height="847" alt="image" src="https://github.com/user-attachments/assets/f02632f4-bedb-47c3-9302-0a92a63a298c" />

## Verify the new lease on PC1

I ran `ipconfig /renew` again. This time PC1 received **192.168.1.100**, the first address in the configured pool. The subnet mask changed to **255.255.255.0** and the default gateway matched the router’s LAN address, **192.168.1.1**.

<img width="1062" height="795" alt="image" src="https://github.com/user-attachments/assets/f80c991d-6aa0-4b80-9c90-65765cfcfcd0" />

## Confirm lab completion

Server Academy marked **4 of 4 tasks complete**, including the check for the remaining offline device. The command output below shows PC1’s lease. The simulator’s task list confirms completion of the remaining device check.

<img width="1877" height="894" alt="image" src="https://github.com/user-attachments/assets/9f075f39-c7f1-4ba6-9d25-fc7a58384b3a" />

## What I learned

The most useful comparison was running the same command before and after the router change. The first request timed out. The second returned an address in the expected range and the correct gateway. That gave me a way to verify the fix without assigning a static IP.

In a support ticket, I would also test gateway reachability, DNS resolution and web access from each affected device before reporting full internet connectivity.
