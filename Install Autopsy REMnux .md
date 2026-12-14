Install Autopsy 4.23.1 on REMnux (Ubuntu 24.04)

1. Download Autopsy from GitHub
GitHub link: https://github.com/sleuthkit/autopsy/releases/tag/autopsy-4.23.1
Download autopsy-4.23.1.zip and save it in the Downloads folder. Do not download the source code ZIP.


2. Extract Autopsy
cd ~/Downloads
unzip autopsy-4.23.1.zip


3. Install prerequisites
cd ~/Downloads/autopsy-4.23.1/linux_macos_install_scripts
sudo apt update
chmod +x *.sh
./install_prereqs_ubuntu.sh


4. Install Java 21
sudo apt install openjdk-21-jdk -y
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64


5. Install Sleuth Kit 4.15.0
./install_tsk_from_src.sh -p "$HOME/Downloads/sleuthkit" -b sleuthkit-4.15.0
sudo ldconfig

6. Configure Autopsy
cd ~/Downloads/autopsy-4.23.1
chmod +x unix_setup.sh
./unix_setup.sh -j /usr/lib/jvm/java-21-openjdk-amd64


7. Run Autopsy
./bin/autopsy


8. Create application and desktop shortcuts (optional)
mkdir -p ~/.local/share/applications ~/Desktop

cat > ~/.local/share/applications/autopsy.desktop <<EOF
[Desktop Entry]
Name=Autopsy 4.23.1
Comment=Digital Forensics Tool
Exec=$HOME/Downloads/autopsy-4.23.1/bin/autopsy
Icon=$HOME/Downloads/autopsy-4.23.1/icon.ico
Terminal=false
Type=Application
Categories=Utility;Security;
EOF

cp ~/.local/share/applications/autopsy.desktop ~/Desktop/
chmod +x ~/Desktop/autopsy.desktop
gio set ~/Desktop/autopsy.desktop metadata::trusted true


9. Create a terminal shortcut (optional)
echo 'alias autopsy4="$HOME/Downloads/autopsy-4.23.1/bin/autopsy"' >> ~/.bashrc
source ~/.bashrc


To launch Autopsy anytime:
autopsy4

