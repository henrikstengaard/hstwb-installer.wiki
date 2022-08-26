Install Raspberry Pi OS with following steps:
1. Prepare Micro-SD card with Raspberry Pi OS:
   - [Prepare Micro SD card with Raspberry Pi OS Lite 64 bit](#Prepare-Micro-SD-card-with-Raspberry-Pi-OS-Lite-64-bit).
   - [Prepare Micro SD card with Raspberry Pi OS Lite 32 bit](#Prepare-Micro-SD-card-with-Raspberry-Pi-OS-Lite-32-bit).
2. [Boot and setup Raspberry Pi OS](#Boot-and-setup-Raspberry-Pi-OS).

Prepare Raspberry Pi OS by writing to storage device (Micro-SD) using method described below.

## Raspberry Pi Imager

Download and install Raspberyr Pi Imager with following steps:

1. Open https://www.raspberrypi.com/software/ in browser.

[<img src="screenshots/raspberry_pi_imager_1.png" width="50%" alt="Download Raspberry Pi Imager" />](screenshots/raspberry_pi_imager_1.png)

2. Download and install Raspberry Pi Imager for your operating system: Windows, macOS or Linux.

Download and install Raspberyr Pi Imager with following steps:

1. Start Raspberry Pi Imager

[<img src="screenshots/raspberry_pi_imager_2.png" width="50%" alt="Main menu" />](screenshots/raspberry_pi_imager_2.png)

2. Click "CHOOSE OS".

[<img src="screenshots/raspberry_pi_imager_3.png" width="50%" alt="Choose OS" />](screenshots/raspberry_pi_imager_3.png)

3. Click "Raspberry Pi OS (other)".

[<img src="screenshots/raspberry_pi_imager_4.png" width="50%" alt="Choose Raspberry Pi OS" />](screenshots/raspberry_pi_imager_4.png)

4. Click "Raspberry Pi OS Lite (32-bit)".

[<img src="screenshots/raspberry_pi_imager_5.png" width="50%" alt="Choose Raspberry Pi OS Lite" />](screenshots/raspberry_pi_imager_5.png)

5. Click "CHOOSE STORAGE".

[<img src="screenshots/raspberry_pi_imager_6.png" width="50%" alt="Choose storage" />](screenshots/raspberry_pi_imager_6.png)

6. Click storage device.

[<img src="screenshots/raspberry_pi_imager_7.png" width="50%" alt="Ready to write" />](screenshots/raspberry_pi_imager_7.png)

7. Click "Write" to start writing Raspberry Pi Lite OS to storage device.

[<img src="screenshots/raspberry_pi_imager_8.png" width="50%" alt="Erase warning" />](screenshots/raspberry_pi_imager_8.png)

8. Click "YES" to continue.

[<img src="screenshots/raspberry_pi_imager_9.png" width="50%" alt="Writing Raspberry Pi OS Lite" />](screenshots/raspberry_pi_imager_9.png)

9. Wait for Raspberry Pi Imager to finish writing.
10. Eject storage device.
11. Insert storage device in Raspberry Pi and power on Raspberry Pi.

## Login

Raspberry Pi OS Lite is configured with a default user `pi` and password `raspberry`.

Login to Raspberry Pi OS with following steps:
1. Enter username `pi`
2. Enter password `raspberry`.

[<img src="screenshots/raspberry_pi_os_1_login.png" width="50%" alt="Raspberry Pi OS login" />](screenshots/raspberry_pi_os_1_login.png)

It's recommended to change the default password for security reasons with following steps:
1. Type `passwd` and press enter.
2. Enter current password and press enter.
3. Enter new password and press enter.
4. Enter new password again and press enter.

[<img src="screenshots/raspberry_pi_os_2_passwd.png" width="50%" alt="Change default password" />](screenshots/raspberry_pi_os_2_passwd.png)

## Network

Configure network LAN or WiFi connection to install updates and HstWB Installer.

### LAN

Configure LAN by connecting ethernet cable and Raspberry Pi will automatically get an ip-address from local network DHCP server.

### WiFi

Configure WiFi with following steps:
1. Run `sudo raspi-config`.

[<img src="screenshots/raspberry_pi_os_3_run_raspi-config.png" width="50%" alt="Run raspi-config" />](screenshots/raspberry_pi_os_3_run_raspi-config.png)

2. Select `1 System Options`.

[<img src="screenshots/raspberry_pi_os_4_raspi-config_main.png" width="50%" alt="Raspi-config main menu" />](screenshots/raspberry_pi_os_4_raspi-config_main.png)

3. Select `S1 Wireless LAN`.

[<img src="screenshots/raspberry_pi_os_5_raspi-config_system.png" width="50%" alt="Raspi-config system menu" />](screenshots/raspberry_pi_os_5_raspi-config_system.png)

4. Select the contry where the Raspberry Pi is located.
5. Enter SSID.

[<img src="screenshots/raspberry_pi_os_6_raspi-config_ssid.png" width="50%" alt="Raspi-config SSID" />](screenshots/raspberry_pi_os_6_raspi-config_ssid.png)

6. Enter passphrase.

[<img src="screenshots/raspberry_pi_os_7_raspi-config_passphrase.png" width="50%" alt="Raspi-config passphrase" />](screenshots/raspberry_pi_os_7_raspi-config_passphrase.png)

7. Exit raspi-config by pressing ESC key twice.

WiFi connection should be ready to use within 10-30 seconds after configuring it.

### Test internet connection

Verify internet connection with following command:
```
ping www.google.com
```

Ping output should look like this, when internet connection is working:
```
PING www.google.com (142.250.181.228) 56(84) bytes of data.
64 bytes from fra16s56-in-f4.1e100.net (142.250.181.228): icmp_seq=1 ttl=109 time=43.8 ms
64 bytes from fra16s56-in-f4.1e100.net (142.250.181.228): icmp_seq=2 ttl=109 time=44.0 ms
64 bytes from fra16s56-in-f4.1e100.net (142.250.181.228): icmp_seq=3 ttl=109 time=43.6 ms
64 bytes from fra16s56-in-f4.1e100.net (142.250.181.228): icmp_seq=4 ttl=109 time=43.8 ms
64 bytes from fra16s56-in-f4.1e100.net (142.250.181.228): icmp_seq=5 ttl=109 time=44.0 ms
^C
--- www.google.com ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4003ms
rtt min/avg/max/mdev = 43.630/43.843/44.002/0.138 ms
```

Press `CTRL + C` to stop pinging.

## SSH remote connection

Enabling SSH is optional and mostly for convenience as it allows remote connection with copy & paste of commands to run instead of typing them directly on the Raspberry Pi.

**It's highly recommended to change the default password with SSH connections enabled and avoid having the Raspberry Pi's ip-address exposed to the internet via NAT routing unless further security measures are configured like firewall autoban of brute force connections and such!**

Enable SSH connection with following steps:
1. Run `sudo raspi-config`.

[<img src="screenshots/raspberry_pi_os_3_run_raspi-config.png" width="50%" alt="Run raspi-config" />](screenshots/raspberry_pi_os_3_run_raspi-config.png)

2. Select `3 Interface Options`.

[<img src="screenshots/raspberry_pi_os_4_raspi-config_main.png" width="50%" alt="Raspi-config main menu" />](screenshots/raspberry_pi_os_4_raspi-config_main.png)

3. Select `I2 SSH`.

[<img src="screenshots/raspberry_pi_os_9_raspi-config_interface.png" width="50%" alt="Ping" />](screenshots/raspberry_pi_os_9_raspi-config_interface.png)

4. Select `Yes` to enable SSH connections.
5. Exit raspi-config by pressing ESC key twice.

To connect to Raspberry Pi with SSH get ip-address with following steps:
1. Run `ifconfig`.
```
eth0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether xx:xx:xx:xx:xx:xx  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 14  bytes 1800 (1.7 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 14  bytes 1800 (1.7 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

wlan0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.0.150  netmask 255.255.255.0  broadcast 192.168.0.255
        inet6 xxxx::xxxx:xxxx:xxxx:xxxx  prefixlen 64  scopeid 0x20<link>
        ether xx:xx:xx:xx:xx:xx  txqueuelen 1000  (Ethernet)
        RX packets 70229  bytes 93282038 (88.9 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 20561  bytes 2015384 (1.9 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

```

Raspberry Pi ip-address is listed as `eth0 inet` for etnernet connection or `wlan0 inet` for wifi connection.

Connect to Raspberry Pi with SSH connection on Windows 10, macOS or Linux with following command, if ip-address is 192.168.0.150:
```
ssh pi@192.168.0.150
```

Type `yes` and enter to continue. This is only required first time SSH connection is made.

Older versions of Windows might have to use PuTTY to connect to Raspberry Pi with SSH.

## Update Raspberry Pi OS Software Configuration Tool

Update Raspberry Pi OS Software Configuration Tool to latest version with following steps:
1. Run `sudo raspi-config`.

[<img src="screenshots/raspberry_pi_os_3_run_raspi-config.png" width="50%" alt="Run raspi-config" />](screenshots/raspberry_pi_os_3_run_raspi-config.png)

2. Select `8 Update`.
   - Wait a few minutes for updates to be downloaded and installed.
3. Exit raspi-config by pressing ESC key.

## Update package lists

To installing software on Raspberry Pi OS it's recommended to download the latest package lists from the repositories and "updates" them to get information on the newest versions of packages and their dependencies.

Update package lists with following command:
1. Run `sudo apt-get update`.
   - Wait a few seconds for package lists to be updated.

[<img src="screenshots/raspberry_pi_os_10_apt-get_update.png" width="50%" alt="Update package lists" />](screenshots/raspberry_pi_os_10_apt-get_update.png)