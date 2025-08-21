# Manual Setup (Without Using Script)

This guide walks you through the process of manually configuring your equipment without using the provided script.

Please be sure to read the disclaimer before using this guide!!!

<details>

<summary>1. Preparing Your UniFi Equipment</summary>

# Preparing Your UniFi Equipment

The following section provides instructions for configuring settings in your UniFi interface.

## Step 1: Set Up Internet Connection Information

1. Open a browser and go to 192.168.1.1 (may vary on your network) to access your UniFi Console Interface.

2. Log in with your UniFi credentials.

3. Navigate to the following location `Network / Settings / Internet / [Connection]`

4. Complete all of the following fields:

- Name: `Google Fiber Business`
- Port: `Choose The WAN Port For Your Connection`
- IPv4 Connection: `Static IP`
- IPv4 Address: `Primary Address Provided by Google Fiber`
- Subnet Mask: `Provided By Google Fiber`
- Gateway IP: `Provided By Google Fiber`

5. Add your IP Block addresses under the Additional IP Addresses field. (The /XX for your static addresses will be provided to you by Google Fiber)

- Add each address in your IP block as XXX.XXX.XXX.XXX/XX

6. (OPTIONAL) Complete the following fields to enable IPv6:

- IPv6 Connection: `SLAAC`
- IPv6 Type: `Prefix Delegation`
- Prefix Delegation Size: `56` (This may or may not work for your connection)

7. Apply Connection Changes

## Step 2: Enable SSH

1. Navigate to the following location `Network / Settings / Control Plane / Console`

2. Check the box to enable SSH

3. Provide a secure password for the SSH connection. (Note this down as it is needed later)

4. Click Enable

</details>

<details>

<summary>2. Connecting To Your UniFi Equipment</summary>

# Connecting To Your UniFi Equipment

For this section you can use your preferred SSH client to connect to your equipment.

Connect to your equipment with the following command:

``` bash
ssh <username>@<ip-address>
```

The following provides tips for establishing a connection:

- UniFi consoles typically use the username `root`.
- The password is the password set in Step 2.3 of the Preparing Your UniFi Equipment section.
- You may be asked to accept a certificate when connecting. You should do this.

## !! IMPORTANT !!

Take note of the disclaimer as this may void your warranty!

</details>

<details>

<summary>3. Getting The Interface Name</summary>

## Getting The Interface Name

Get the interface name for your WAN port by running the following command:

``` bash
ip -o -4 addr show | awk '{split($4,a,"/"); ip=a[1]; if (ip !~ /^127\./ && ip !~ /^10\./ && ip !~ /^172\.(1[6-9]|2[0-9]|3[0-1])\./ && ip !~ /^192\.168\./ && ip !~ /^169\.254\./) print $2, ip}'
```

Running this command will print out a list of network adapters with IP addresses such as:

```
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

</details>

<details>

<summary>4. Check For UDHCPC</summary>

## Check For UDHCPC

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


## !! IMPORTANT !!

If either of these two commands return `No such file or directory`, this guide will not work for your controller!

Do NOT continue as this may prevent your controller from booting and remember to disable SSH.

</details>

<details>

<summary>5. Adding The CRON Job</summary>

## Adding The CRON Job

Use the following command to start editing the CRON file for your controller:

``` bash
crontab -e
```

Add a line to the end of the file with the following CRON entry:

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

- Typing `i` will allow you to insert text into the editor.
- Typing `:wq` will save and close the editor.

# !! IMPORTANT !!

</details>

<details>

<summary>6. Reboot Your UniFi Controller</summary>

## Reboot Your UniFi Controller

Use the following command to reboot your UniFi controller:

``` bash
reboot
```

Note: Your internet connection should be working again after the controller fully boots and you should be able to assign the static IP addresses to their own vlans.

</details>

<details>

<summary>7. Disable SSH</summary>

## Disable SSH

1. Navigate to the following location `Network / Settings / Control Plane / Console`

2. Check the box to disable SSH

3. Click Disable

</details>