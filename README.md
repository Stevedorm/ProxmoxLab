# ProxmoxLab
The process of setting up and using my old laptop as a proxmox machine


# Setting up the machine over Wi-Fi

With Proxmox, there isn't a direct built in way to configure over Wi-Fi, and unfortunately due to my internet constraints at home, a wired connection is not an option (aka my router doesn't have Ethernet and my full home internet is wireless.


Preparing a USB Drive for Offline Package Installation

After installing Proxmox VE 9.2.2 on the laptop, I needed to get it onto my Wi-Fi network. Proxmox does not officially support Wi-Fi, and a fresh install does not include the wireless tools (wpasupplicant, iw) or the firmware needed for the laptop's Wi-Fi adapter. The laptop has no Ethernet port, so I first tried tethering through an iPhone hotspot over USB-C. The iPhone was detected by lsusb, but no network interface ever appeared in ip -br link. Linux needs usbmuxd to pair with an iPhone, and it is not installed by default, so I could not install anything over that connection. I decided to download the required packages on a separate Windows machine and transfer them by USB drive instead.

The USB drive I had on hand was the one I used to flash the Proxmox installer ISO. Because of that, Windows treated it as a read-only optical disc, split it into two drives (D: and E:), and refused to format it normally. Since the installer was no longer needed, I wiped the drive using diskpart from an elevated Command Prompt:

I ran diskpart, then list disk to identify the USB drive by its size.
I ran select disk X (X being the USB drive's disk number) followed by clean to erase the ISO data.
I ran create partition primary, format fs=fat32 quick, and assign to create a single, standard FAT32 volume readable by both Windows and Debian.

Downloading the .deb packages

Proxmox VE 9 is based on Debian 13 ("trixie"), so I downloaded packages for that release. On the Windows machine, I went to packages.debian.org, searched for each package, selected trixie, and downloaded the amd64 .deb file from the bottom of each page. The packages I downloaded were:

wpasupplicant
iw
libnl-3-200, libnl-genl-3-200, libnl-route-3-200
libpcsclite1
the firmware package matching the laptop's Wi-Fi chipset (e.g., firmware-iwlwifi for Intel)

I copied all of the .deb files onto the USB drive. On the Proxmox laptop, I plan to mount the drive (mount /dev/sdb1 /mnt/usb) and install everything with dpkg -i /mnt/usb/*.deb, then download and install any missing dependencies that dpkg reports.


<ol>
  <li>Identifying the wifi interface</li>
  <ul>
    <li></li>
  </ul>
</ol>
