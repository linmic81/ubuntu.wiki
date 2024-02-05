Welcome to the ubuntu wiki!


# Install new version of zoom 



sudo dpkg -i zoom_amd64.deb

[sudo] password for mars: 
(Reading database ... 233062 files and directories currently installed.)
Preparing to unpack zoom_amd64.deb ...
Unpacking zoom (5.16.2.8828) over (5.16.1.8561) ...
run post uninstall script, action is upgrade ...
Setting up zoom (5.16.2.8828) ...
run post install script, action is configure...
Processing triggers for mailcap (3.70+nmu1ubuntu1) ...
Processing triggers for gnome-menus (3.36.0-1ubuntu3) ...
Processing triggers for desktop-file-utils (0.26-1ubuntu3) ...
Processing triggers for shared-mime-info (2.1-2) ...


--------------------------------------------------------------------

sudo dpkg -i zoom_amd64.deb

(Reading database ... 243970 files and directories currently installed.)
Preparing to unpack zoom_amd64.deb ...
Unpacking zoom (5.17.1.1840) over (5.16.2.8828) ...
run post uninstall script, action is upgrade ...
Setting up zoom (5.17.1.1840) ...
run post install script, action is configure...
Processing triggers for mailcap (3.70+nmu1ubuntu1) ...
Processing triggers for gnome-menus (3.36.0-1ubuntu3) ...
Processing triggers for desktop-file-utils (0.26-1ubuntu3) ...
Processing triggers for shared-mime-info (2.1-2) ...

mars@solar:~/Downloads$ 


--------------------------------------------------------------------



# install chromium, line app 

# sudo snap install chromium


# The easiest solution is to install Chromium (or Google Chrome), and run LINE on top of it.

Install Chromium for the Ubuntu repository
Run Chromium
Within Chromium, go to http://line.me/ click on "Download" then click on "Chrome"

Click "Install"
The LINE app should start, asking you to enter your password

# install whatsapp
# sudo snap install whatsapp-for-linux

# install FB messenger
# sudo apt install caprine

# caprine messenger works!


# do not install franz - bad


# Launch the Fraz messenger application from the launcher button under the Applications.
# create an account and login to Fraz; select messenger
# launch messenger; close it for pro version offering
# launch again. login to messenger.

# To reset the keyring on Ubuntu, you can either use the terminal or the file manager. 
# In the terminal, use the command 

# rm ~/.local/share/keyrings -fr

# to remove the keyring directory and its contents. 
# In the file manager, navigate to the ~/.gnome2/keyrings/ directory and delete 
# any files ending with ".keyring". After resetting, 
# choose not to set up any keyring password and opt for unsafe storage to prevent future password prompts.

-- -----------------

We can install the package virtualbox-guest-additions-iso in the host Ubuntu.

sudo apt-get install virtualbox-guest-additions-iso


The .iso file with an image of the OSE edition of the guest additions CD will install in the host directory /usr/share/virtualbox/VBoxGuestAdditions.iso. Mount this .iso file as a CD in your virtual machine's settings. In the guest you will then have access to a CD-ROM with the installer.

sudo apt-get install virtualbox-guest-additions-iso

---- output messages

Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  binutils binutils-common binutils-x86-64-linux-gnu build-essential cpp-12
  dctrl-tools dkms dpkg-dev fakeroot g++ g++-11 gcc gcc-11 gcc-12
  libalgorithm-diff-perl libalgorithm-diff-xs-perl libalgorithm-merge-perl
  libasan6 libasan8 libbinutils libc-dev-bin libc-devtools libc6-dev libcc1-0
  libcrypt-dev libctf-nobfd0 libctf0 libdouble-conversion3 libdpkg-perl
  libfakeroot libfile-fcntllock-perl libgcc-11-dev libgcc-12-dev
  libgsoap-2.8.117 libitm1 liblsan0 liblzf1 libmd4c0 libnsl-dev libpcre2-16-0
  libqt5core5a libqt5dbus5 libqt5gui5 libqt5network5 libqt5opengl5
  libqt5printsupport5 libqt5svg5 libqt5widgets5 libqt5x11extras5
  libsdl1.2debian libstdc++-11-dev libtirpc-dev libtsan0 libtsan2 libubsan1
  libxcb-xinerama0 libxcb-xinput0 linux-libc-dev lto-disabled-list make
  manpages-dev qt5-gtk-platformtheme qttranslations5-l10n rpcsvc-proto
  virtualbox virtualbox-dkms virtualbox-qt
Suggested packages:
  binutils-doc gcc-12-locales cpp-12-doc debtags menu debian-keyring
  g++-multilib g++-11-multilib gcc-11-doc gcc-multilib autoconf automake
  libtool flex bison gcc-doc gcc-11-multilib gcc-11-locales gcc-12-multilib
  gcc-12-doc glibc-doc git bzr qt5-image-formats-plugins qtwayland5
  libstdc++-11-doc make-doc vde2
The following NEW packages will be installed:
  binutils binutils-common binutils-x86-64-linux-gnu build-essential cpp-12
  dctrl-tools dkms dpkg-dev fakeroot g++ g++-11 gcc gcc-11 gcc-12
  libalgorithm-diff-perl libalgorithm-diff-xs-perl libalgorithm-merge-perl
  libasan6 libasan8 libbinutils libc-dev-bin libc-devtools libc6-dev libcc1-0
  libcrypt-dev libctf-nobfd0 libctf0 libdouble-conversion3 libdpkg-perl
  libfakeroot libfile-fcntllock-perl libgcc-11-dev libgcc-12-dev
  libgsoap-2.8.117 libitm1 liblsan0 liblzf1 libmd4c0 libnsl-dev libpcre2-16-0
  libqt5core5a libqt5dbus5 libqt5gui5 libqt5network5 libqt5opengl5
  libqt5printsupport5 libqt5svg5 libqt5widgets5 libqt5x11extras5
  libsdl1.2debian libstdc++-11-dev libtirpc-dev libtsan0 libtsan2 libubsan1
  libxcb-xinerama0 libxcb-xinput0 linux-libc-dev lto-disabled-list make
  manpages-dev qt5-gtk-platformtheme qttranslations5-l10n rpcsvc-proto
  virtualbox virtualbox-dkms virtualbox-guest-additions-iso virtualbox-qt
0 upgraded, 68 newly installed, 0 to remove and 2 not upgraded.
Need to get 201 MB of archives.
After this operation, 618 MB of additional disk space will be used.
Do you want to continue? [Y/n] y

-- ------------------------

Setting up virtualbox (6.1.48-dfsg-1~ubuntu1.22.04.1) ...
Setting up virtualbox-qt (6.1.48-dfsg-1~ubuntu1.22.04.1) ...
Processing triggers for mailcap (3.70+nmu1ubuntu1) ...
Processing triggers for desktop-file-utils (0.26-1ubuntu3) ...
Processing triggers for hicolor-icon-theme (0.17-2) ...
Processing triggers for gnome-menus (3.36.0-1ubuntu3) ...
Processing triggers for libc-bin (2.35-0ubuntu3.6) ...
Processing triggers for man-db (2.10.2-1) ...
Processing triggers for shared-mime-info (2.1-2) ...
solar@solar8:~/Desktop$ 

--- ------------------------------------------------

Citrix Workspace  / ICA Client
https://www.citrix.com/downloads/workspace-app/linux/workspace-app-for-linux-latest.html

file   icaclient_23.11.0.82_amd64.deb

sudo apt install -f ./Downloads/icaclient_23.11.0.82_amd64.deb

-- installation instructions
https://docs.citrix.com/en-us/citrix-workspace-app-for-linux/install.html

Run the installation using one of the following commands:

    apt – Use the following command to install the Citrix Workspace app with dependency:
     sudo apt install -f ./icaclient_<version>._amd64.deb
      

    To install the USB package, run the following command:
     sudo apt install -f ctxusb_<version>._amd64.deb
      

    dpkg -i – Use the following command to install the Citrix Workspace app:

     sudo dpkg -i icaclient_<version>_amd64.deb
     sudo apt-get -f install
      

    To install the USB package, run the following command:

     sudo dpkg -i ctxusb_<version>_amd64.deb
     sudo apt-get -f install
      

    gdebi – Use the following command to install the Citrix Workspace app:

     gdebi icaclient_<version>_amd64.deb
      

    To install the USB package, run the following command:

     gdebi ctxusb_<version>_amd64.deb
      

    Note:
    The ctxusb package is optional to support the generic USB redirection feature





