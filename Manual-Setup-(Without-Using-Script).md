# THIS GUIDE IS OUTDATED - PLEASE USE THE GUIDE AT: 
# https://www.thefloofyfox.com/guides/technical/gfiber-with-unifi

# Manual Setup (Without Using Script)

This guide walks you through the process of manually configuring your equipment without using the provided script.

Please be sure to read the disclaimer before using this guide!!!

Table of Contents
---
- [Step 1: Set Up Networking](#step-1-set-up-networking)
- [Step 2: Enable SSH](#step-2-enable-ssh)
- [Step 3: Connecting To Your UniFi Equipment](#step-3-connecting-to-your-unifi-equipment)
- [Step 4: Getting The Interface Name](#step-4-getting-the-interface-name)
- [Step 5: Check For UDHCPC](#step-5-check-for-udhcpc)
- [Step 6: Adding The CRON Job](#step-6-adding-the-cron-job)
- [Step 7: Reboot Your UniFi Controller](#step-7-reboot-your-unifi-controller)
- [Step 8: Disable SSH](#step-8-disable-ssh)

## Step 1: Set Up Networking

Open a browser and go to `192.168.1.1` (may vary depending on your network configuration) to access your UniFi Controllers Interface.

Log in with your UniFi controllers username and password (Must be the account listed as Owner).

Navigate to the following location `Network / Settings / Internet / [Connection]`.

Complete all of the following fields:

- Name: `Google Fiber Business`
- Port: `Choose The WAN Port For Your Connection`
- IPv4 Connection: `Static IP`
- IPv4 Address: `Primary Address Provided by Google Fiber`
- Subnet Mask: `Provided By Google Fiber`
- Gateway IP: `Provided By Google Fiber`

Add your IP Block addresses under the Additional IP Addresses field. (The /XX for your static addresses will be provided to you by Google Fiber)

- Add each address in your IP block as XXX.XXX.XXX.XXX/XX

(OPTIONAL) Complete the following fields to enable IPv6:

- IPv6 Connection: `SLAAC`
- IPv6 Type: `Prefix Delegation`
- Prefix Delegation Size: `56` (This may or may not work for your connection)

Apply the connection changes.

## Step 2: Enable SSH

Navigate to the following location `Network / Settings / Control Plane / Console`.

Check the box to enable SSH.

Provide a secure password for the SSH connection. (Note this down as it is needed later)

Click Enable.


## Step 3: Connecting To Your UniFi Equipment

For this step you can use your preferred SSH client to connect to your equipment.

Connect to your equipment with the following command:

``` bash
ssh <username>@<ip-address>
```

The following provides tips for establishing a connection:

- UniFi controllers typically use the username `root`.
- The password is the password set in Step 2.
- You may be asked to accept a certificate when connecting. You should do this.


## Step 4: Getting The Interface Name

Get the interface name for your WAN port by running the following command:

``` bash
ip -o -4 addr show | awk '{split($4,a,"/"); ip=a[1]; if (ip !~ /^127\./ && ip !~ /^10\./ && ip !~ /^172\.(1[6-9]|2[0-9]|3[0-1])\./ && ip !~ /^192\.168\./ && ip !~ /^169\.254\./) print $2, ip}'
```

Running this command will print out a list of network adapters with IP addresses such as:

``` txt
eth8 XXX.XXX.XXX.XXX
eth8 XXX.XXX.XXX.XXX
eth9 XXX.XXX.XXX.XXX
eth9 XXX.XXX.XXX.XXX
```

You will want to take note of the `eth8` portion of the output to the left of the primary IP address given to you by Google Fiber.

Additional help for determining which interface name to use:
- The interface name will be to the left of your primary IP address.
- This will show duplicated interface names for all addresses you have added to your router.
- The interface name will typically end in a number 1 less than the WAN port you are using.

## Step 5: Check For UDHCPC

Run the following two commands to verify UDHCPC is available:

``` bash
find /usr/bin/busybox-legacy/udhcpc
```

This will return `/usr/bin/busybox-legacy/udhcpc` if it is available.

Else it will return `No such file or directory`.

``` bash
find /usr/share/ubios-udapi-server/ubios-udhcpc-script
```
This will return `/usr/share/ubios-udapi-server/ubios-udhcpc-script` if it is available.

Else it will return `No such file or directory`.

!! IMPORTANT !!

If either of these two commands return `No such file or directory`, this guide will not work for your controller!

Do NOT continue as this may prevent your controller from booting and remember to disable SSH.


## Step 6: Adding The CRON Job

Use the following command to start editing the CRON file for your controller:

``` bash
crontab -e
```

Add a new line to the end of the file with the following CRON entry replacing the interface name and IP address:

``` bash
@reboot sleep 60 && /usr/bin/busybox-legacy/udhcpc --foreground --interface {{interface_name}} --script /usr/share/ubios-udapi-server/ubios-udhcpc-script -r {{primary_ip_address}} >/var/log/udhcpc.log 2>&1 &
```

Replace the following placeholders in the above cron entry:

- {{interface_name}} with the interface name found in the Getting the Interface Name section of this guide such as `eth8`.
- {{primary_ip_address}} with the primary IP address given to you by Google Fiber inf the form `XXX.XXX.XXX.XXX`.

The cron entry should look something similar to the below entry after replacing the placeholders.

``` bash
@reboot sleep 60 && /usr/bin/busybox-legacy/udhcpc --foreground --interface eth8 --script /usr/share/ubios-udapi-server/ubios-udhcpc-script -r 0.0.0.0 >/var/log/udhcpc.log 2>&1 &
```

Help with using the cron editor:

- Typing `i` will allow you to type text into the editor.
- Pressing `ESC` and typing `:wq` will save and close the editor.

## Step 7: Reboot Your UniFi Controller

Use the following command to reboot your UniFi controller:

``` bash
reboot
```

This will disconnect your SSH session and you can safely close the ssh client.

Note: Your internet connection should be working again after the controller fully boots and you should be able to assign the static IP addresses to their own vlans.

## Step 8: Disable SSH

Navigate to the following location `Network / Settings / Control Plane / Console` in the UniFi controller interface.

Check the box to disable SSH.

Click Disable.
