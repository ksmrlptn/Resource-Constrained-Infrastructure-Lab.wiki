**Phase 1:** Remove physical write-protect screw

**_this step helps_**

https://www.ifixit.com/Guide/Lenovo+11e+ThinkPad+Chromebook+Write-Protect+Screw+Removal/149879

***

**Phase 2:** Boot to developer mode

step 1: while the device is off, press **esc + refresh** (circular arrow key) and then tap power button.

step 2: press **ctrl + D** once you see a recovery screen saying "Chrome OS is missing or damage" and _don't panic._

step 3: press **Enter** because it will ask you to confirm to turn on Develop Mode.

step 4: the device will wipe itself and reboot. it will take 5 mins.

***

**Phase 3:** Run a firmware script

step 1: connect to a wifi but do not sign in, just use a guest account.

step 2: press **ctrl + alt + T** to pull up Chrome OS command line terminal

step 3: type **shell** and **Enter** to change it to chronos@localhost

step 4: type or paste this script: **`curl -LO mrchromebox.tech/firmware-util.sh && sudo bash firmware-util.sh`**

***

**Phase 4:** Custom UEFI firmware installation

step 1: look for install/update full ROM firmware

step 2: the script will ask you to save a back up (it's important to say yes and have a back up just in case. you should have a spare usb flash drive) or if you don't want a back up, you can say no and just continue.

step 3: let the script finish, once it's done, shutdown the device.

**_this helps_**

https://docs.mrchromebox.tech/docs/fwscript.html

https://docs.mrchromebox.tech/docs/boot-modes/

https://docs.mrchromebox.tech/docs/firmware/

***

**Phase 5:** Linux installation

step 1: download an iso file of your chosen linux os

step 2: using a separate laptop, use a balena etcher or rufus to flash the linux iso file to the usb flash drive

step 3: once its done, insert it to the chromebook machine and then install it.

Alternative if you don't have another laptop.

_**you need an OTG adapter**_

step 2 of Phase 5 for alternative flash: download an app in playstore (etchdroid ISO to USB Writer)

**_this helps_**

https://etchdroid.app/

step 3 of Phase 5 for alternative flash: once it's done, insert it to the chromebook machine and then install it.

***

**THE SOLUTION TO A PROBLEM I HAVE ENCOUNTERED**

- after booting from mrchromebox's uefi at systemd or grub's screen I pressed **"e"**

- and then on the last line of this **"archisobasedir=arch archisosearchuuid=2026-02-01-05-47-00"** I have added this **"Intel_idle.max_cstate=1"**

- then press that circular button to continue

**_this helps_**

https://bugzilla.kernel.org/show_bug.cgi?id=109051

- after the installation I didn't boot automatically, I do: **ls/boot/loader/entries/** and then edited the **"conf"** I have found
and added this **"intel_idle.max_cstate=1"** to the last entry of **"option"**

- and then save the file and rebuild through **"pacman -S intel-ucode"** and after that reboot the system


***

_voila! I have now an archlinux machine running on my outdated chromebook._

**commentary:**
I want to use debian but I am already starting to get comfortable with archlinux. ubuntu was the first system we use during my college days.
some commands in command line interface were the same, they differ in package manager. arch base uses pacman, debian base uses apt, red hat base uses yum and dnf, and there are those with independent package management like gentoo uses portage, opensuse uses zypper, those modern built from scratch like nixos uses nix, void uses xbps, and alpine uses apk. termux uses pkg.



