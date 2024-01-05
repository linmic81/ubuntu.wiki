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
sudo snap install chromium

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
