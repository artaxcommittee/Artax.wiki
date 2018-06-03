![](https://github.com/NinjaFoot/Artax-XAX-/blob/master/ArtaxLogoBlacktext.png)
##  Artax Masternode Guide: Cold Windows or Mac Local Wallet + Linux VPS
Following this guide will allow you to set up an Artax Masternode. The method used in this guide is a more comprehensive approach to setting up a masternode for Artax. For a simpler approach, you may try the auto-install script guide located here: [https://github.com/artaxcommittee/Artax/wiki/Artax-Masternode-Guide:-Auto-Install-Script]().
<BR><BR>
Prerequisites:
1. VPS Running Ubuntu 16.04 with at least 1GB RAM
2. 2500 XAX 
### Phase 1: Perform these steps on your local Windows or Mac Wallet
1. Open the Debug Console: Click “`Tools -> Debug Console`” on the top wallet menu bar<BR>

2. Generate Masternode Key and record it (Enter into Debug Console):
    <BR>`masternode genkey`<BR>

3. Generate XAX masternode address and record it (Enter into Debug Console):
 <BR>`getaccountaddress <alias-name>`

4. Send exactly 2500 XAX to the address generated above

5. Generate txid and output index for receipt of 2500 XAX (Enter into Debug Console):
    <BR>`masternode outputs`<BR><BR>(This will return a message that contains a long code followed by a single digit. The long code is your transaction id (txid) and the single digit is the output index.)

6. Open the masternode configuration file directly from the wallet by going to `Tools -> Open Masternode Configuration File`. <BR><BR>Alternatively, you can open the file from this location:
 <BR>Windows Wallet:<BR> `C:\Users\<username>\AppData\Roaming\ArtaxCore\masternode.conf`
 <BR>Mac Wallet:<BR>`~/Library/Application Support/ArtaxCore/masternode.conf`

7. Enter the following into a **single line** within the masternode configuration file:<BR>
`<alias-name> <VPS IP address>:21527 <masternode key> <txid for 2500 XAX> <output index for 2500 XAX>`

8. Save masternode configuration file

9. (optional) Encrypt Windows/Mac Wallet: Click “`Settings -> Encrypt Wallet...`”

10. Backup Windows/Mac Wallet: Click “`File -> Backup Wallet...`”

11. Close Windows/Mac Wallet<BR>

### Phase 2: Perform these steps on your Ubuntu 16.04 VPS
1. Acquire an Ubuntu 16.04 VPS with at least 1GB of RAM from vultr.com (or other provider) and connect to it with an SSH client like PuTTy (Windows) or Terminal (Mac).

2. Enable swap memory on VPS:<BR>
`free`<BR>
`dd if=/dev/zero of=/var/swap.img bs=1024k count=1000`<BR>
`mkswap /var/swap.img`<BR>
`swapon /var/swap.img`<BR>
`free`<BR>

3. Install Dependencies - Run these commands in order, one at a time:<BR>
`sudo apt-get update`<BR>
`sudo apt-get upgrade`<BR>
`sudo apt-get dist-upgrade`<BR>
`sudo apt-get install git`<BR>
`sudo apt-get install software-properties-common`<BR>
`sudo apt-get install build-essential libtool autotools-dev pkg-config libssl-dev`<BR>
`sudo apt-get install libboost-all-dev`<BR>
`sudo apt-get install libevent-dev`<BR>
`sudo apt-get install libminiupnpc-dev`<BR>
`sudo apt-get install autoconf`<BR>
`sudo apt-get install automake`<BR>
`sudo add-apt-repository ppa:bitcoin/bitcoin`<BR>
`sudo apt-get update`<BR>
`sudo apt-get install libdb4.8-dev libdb4.8++-dev`<BR>
   
4. Build Artax from Source<BR>
`cd ~`<BR>
`git clone https://github.com/artaxcommittee/Artax`<BR>
`cd Artax`<BR>
`sudo chmod +x autogen.sh`<BR>
`sudo ./autogen.sh`<BR>
`sudo ./configure`<BR>
`sudo chmod +x share/genbuild.sh`<BR>
`sudo make`<BR>

5. Run Daemon to populate wallet configuration folder (~/.artaxcore)<BR>
`cd ~/Artax/src`<BR>
`./artaxd -daemon`<BR>

6. Kill Daemon<BR>
`killall artaxd`

7. Open configuration file<BR>
`nano ~/.artaxcore/artax.conf`<BR>

8. Paste the following information into the configuration file (ctrl+v to paste, ctrl+x to exit, and then 'y' to save). You will enter your own information after **rpcuser**, **rpcpassword**, **bind**, and **masternodeprivkey**:<BR>
`rpcuser=<long random string>`<BR>
`rpcpassword=<longer random string>`<BR>
`rpcallowip=127.0.0.1`<BR>
`bind=<VPS IP address>:21527`<BR>
`masternode=1`<BR>
`masternodeprivkey=<masternode key>`<BR>
`addnode=45.32.233.39:21527`<BR>
`addnode=144.202.74.29:21527`<BR>
`addnode=199.247.0.99:21527`<BR>
`addnode=35.185.28.120:21527`<BR>
`addnode=45.32.22.238:21527`<BR>
`addnode=140.82.60.29:21527`<BR>
`addnode=108.61.252.205:21527`<BR>
`addnode=45.63.82.193:21527`<BR>
`addnode=46.101.48.90:21527`<BR>
`addnode=132.148.139.228:21527`<BR>
`addnode=121.63.252.178:21512`<BR>
`addnode=199.247.6.97:21527`<BR>
`addnode=173.208.188.35:21527`<BR>
`addnode=52.47.168.149:21527`<BR>
`addnode=144.202.36.100:21544`<BR>
`addnode=207.148.0.96:21527`<BR>
`addnode=54.37.72.144:21532`<BR>
`addnode=104.207.143.189:21527`<BR>
`addnode=165.227.87.76:21529`<BR>
`addnode=207.154.194.110:21527`<BR>

9. Run Daemon to synchronize wallet<BR>
`./artaxd -daemon`

10. Monitor synchronization status until ‘"blocks": <current block num>’ is synchronized with explorer <BR>
`./artax-cli getinfo`

### Phase 3: Perform these steps on your local Windows or Mac Wallet
1. Open Windows/Mac Wallet
2. Click the “`Masternodes`” tab
3. Click the “`My Masternodes`” sub-tab
4. Select the masternode you would like to start (click)
5. Click the “`Start alias`” button
6. You should receive a message stating that your masternode has started successfully

### Notes

**Bind Errors:** if you run artaxd and you get this error: 

>"Error: Unable to bind to IP:21527 on this computer (bind returned error Cannot assign requested address (99))
>Error: Failed to listen on any port. Use -listen=0 if you want this."

Try replacing the 'bind=' line in your VPS artax.conf file with the following:<BR>
<BR>`externalip=<VPS IP address>`<BR>
<BR>Save the file and restart the daemon.<BR>
<BR>
**Connection issues:** if your daemon is not making any connections after a few minutes from starting it with the addnode list above, you may need to update your list of nodes rather than using these.<BR><BR>
The two best ways to get a current node list are:<BR>

A) Copying the most recent list in the #nodes chat on our Discord server, OR...<BR>
B) Visiting [artax.mn.zone](http://artax.mn.zone) and clicking the icon next to 'ADDNODES:'. This will copy a small list of active nodes to your computer's clipboard. You can then paste that list directly in your .conf file.<BR>
<BR>