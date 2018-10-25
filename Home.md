# Welcome to the My-Raspi-Media-Server wiki!


## Media Server 

### Raspberry Pi  +  Deluge - Jackett - Sonarr - Radarr - Lidarr - DLNA - OpenVPN - Socks5 - Ombi. 
### With USB Hard disk Samba Shares.


Samba Share HDD

Deluge Torrent Server

DLNA media server

Movie Torrent Server

TV Torrent Server

Music Torrent Server

Torrent Provider Indexer TorzNAB Server 

VPN Secured Internet access for Downloading

2 Terra Byte Hard Disk


Configure Deluge to Run on Startup
Before we leave the Deluge setup, there is one final detail to attend to. We need to set up the Deluge daemon and WebUI to run automatically when our Raspberry Pi boots up. To do so simply and without the fuss of editing more complicated init files and settings, we’ll simple annotate the rc.local file. Run the following command in a Terminal to do so.


	`sudo nano /etc/rc.local`


With the rc.local file loaded, add the following lines to the end of the file. Note: you do not need to add the the second command ending in “deluge-web” if you are not using the WebGUI. This may also be a good place to add your VPN program, if you’re using one.
# Start Deluge on boot:
	 `sudo -u pi /usr/bin/python /usr/bin/deluged &`
	`sudo -u pi /usr/bin/python /usr/bin/deluge-web &`


Your rc.local file should look something like this when you’re done

From <https://www.howtogeek.com/142044/how-to-turn-a-raspberry-pi-into-an-always-on-bittorrent-box/> 


# Mono

### Add the Mono repository to your system

The package repository hosts the packages you need, add it with the following commands.
Note: the packages should work on newer Raspbian versions too but we only test the ones listed below.


	`sudo apt install apt-transport-https dirmngr`
	
	
	`sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF`
	
	
	`echo "deb https://download.mono-project.com/repo/debian stable-raspbianstretch main" | sudo tee /etc/apt/sources.list.d/mono-official-stable.list`
	
	
	`sudo apt update`


## Install Mono

`sudo apt install mono-devel`


The package mono-devel should be installed to compile code.


From <https://www.mono-project.com/download/stable/#download-lin-raspbian> 

# Install Sonar

### Add Sonarr's repository to your software source

`sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 0xFDA5DFFC`

`sudo echo "deb http://apt.sonarr.tv/ master main" | sudo tee /etc/apt/sources.list.d/sonarr.list`

### Install/Update Sonarr
`sudo apt-get update`
`sudo apt-get install nzbdrone `

Start Sonarr

`mono --debug /opt/NzbDrone/NzbDrone.exe`

Open Browser

http://localhost:8989

From <https://github.com/Sonarr/Sonarr/wiki/Installation> 


`sudo chown -R pi:pi /opt/NzbDrone`

### START UP FOR SONARR

	`sudo nano /etc/systemd/system/sonarr.service`




		`[Unit]`
		`Description=Sonarr Daemon`
		`After=network.target`
		
		`[Service]`
		`User=pi`
		`Restart=always`
		`RestartSec=5`
		`Type=simple`
		`ExecStart=/usr/bin/mono /opt/NzbDrone/NzbDrone.exe`
		`TimeoutStopSec=20`
		
		`[Install]`
		`WantedBy=multi-user.target`
		

	`sudo systemctl enable sonarr`
	
	`sudo service sonarr start`


# Install Radarr



`sudo chown -R pi:pi /opt/Radarr`



`sudo nano /etc/systemd/system/radarr.service`


	`[Unit]`
	`Description=Radarr Daemon`
	`After=network.target`
	
	`[Service]`
	`User=pi`
	`Restart=always`
	`RestartSec=5`
	`Type=simple`
	`ExecStart=/usr/bin/mono /opt/Radarr/Radarr.exe`
	`TimeoutStopSec=20`
	
	`[Install]`
	`WantedBy=multi-user.target`




`sudo systemctl enable radarr`

`sudo service radarr start`




OMBI
Apt repo (The easy way, only Debian based distros)
	• This repo is maintained by @louis-lau. Go bug him on discord if you have problems specifically with the repo. Don't open an issue here.
	• Note that as of now only systemd is supported, not upstart. That means Debian jessie and up, and Ubuntu 15.04 and up.
	• Builds should be in the repo within 15 minutes after releasing on GitHub (stable) or AppVeyor (develop).
	• Yes, I used a funny domain.
	1. Add the apt repository to the apt sources list:
		○ If you would like stable releases execute:
echo "deb [arch=amd64,armhf] http://repo.ombi.turd.me/stable/ jessie main" | sudo tee "/etc/apt/sources.list.d/ombi.list"
		○ If you would like development releases execute this instead:
echo "deb [arch=amd64,armhf] http://repo.ombi.turd.me/develop/ jessie main" | sudo tee "/etc/apt/sources.list.d/ombi.list"
	2. This repo is signed. This means packages get validated before installation. So, to safely download and install Ombi packages the Ombi key needs to be installed:
wget -qO - https://repo.ombi.turd.me/pubkey.txt | sudo apt-key add -
	3. Now update the package list and install Ombi:
sudo apt update && sudo apt install ombi
	4. sudo reboot
	• If no errors are shown, Ombi has been installed successfully and will automatically start at boot time.
Ombi should now be reachable on http://your-ip-address:5000
	• Packages in this repo use systemd, you can use the systemctl or the service command to start, stop, and restart Ombi.
	• If there's ever an update to Ombi:
		○ It will get installed along with all other updates if you:
sudo apt update && sudo apt upgrade
		○ Or you only want to upgrade Ombi:
sudo apt update && sudo apt install ombi
	• If you ever want to switch branches, you can edit /etc/apt/sources.list.d/ombi.list. Replace stable with develop, or the other way around.

From <https://github.com/tidusjar/Ombi/wiki/Installation> 

