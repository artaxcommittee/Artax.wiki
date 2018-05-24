![](https://github.com/NinjaFoot/Artax-XAX-/blob/master/ArtaxLogoBlacktext.png) 

### Disclaimer:<BR>
The type of Masternode setup in this guide is **not** recommended. We strongly urge you to run a cold masternode setup utilizing a linux VPS. In a hot setup, all of your coins are co-located on your masternode, the IP address of which is made public. This poses a security threat to your coins, whereas a cold setup is less risky because the coins are not located on the same device as the masternode. 
<BR><BR>Whatever setup you chose, **always encrypt and backup your wallet** (wallet.dat) file. For information on how to run a cold masternode setup, please see this guide: [Artax Masternode Guide, Step by Step (Windows and Mac)](https://github.com/NinjaFoot/Artax-XAX-/wiki/Artax-Masternode-Guide,-Step-by-Step-(Windows-and-Mac))

##  Artax Hot Wallet Masternode Guide (Windows & Mac)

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
`<alias-name> <Your IP address>:21527 <masternode key> <txid for 2500 XAX> <output index for 2500 XAX>`

8. Save masternode configuration file

9. (optional) Encrypt Windows/Mac Wallet: Click “`Settings -> Encrypt Wallet...`”

10. Backup Windows/Mac Wallet: Click “`File -> Backup Wallet...`”

11. Keep Windows/Mac Wallet open for Phase 2<BR>

### Phase 2: Configure Wallet Configuration File

1. Open the wallet configuration file directly from the wallet by going to `Tools -> Open Wallet Configuration File`. <BR><BR>Alternatively, you can open the file from this location:
 <BR>Windows Wallet:<BR> `C:\Users\<username>\AppData\Roaming\ArtaxCore\artax.conf`
 <BR>Mac Wallet:<BR>`~/Library/Application Support/ArtaxCore/artax.conf`

2. Paste the following information into the configuration file:<BR>
`rpcuser=<long random string>`<BR>
`rpcpassword=<longer random string>`<BR>
`rpcallowip=127.0.0.1`<BR>
`bind=<Your IP Address>:21527`<BR>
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

3. Save and close the artax.conf file<BR>

4. Close the Windows/Mac Wallet<BR>

### Phase 3: Perform these steps on your local Windows or Mac Wallet
1. Restart your Windows/Mac Wallet
2. Click the “`Masternodes`” tab
3. Click the “`My Masternodes`” sub-tab
4. Select the masternode you would like to start (click)
5. Click the “`Start alias`” button
6. You should receive a message stating that your masternode has started successfully

## Notes
<BR>
**Connection issues:** if your wallet is not making any connections after a few minutes from starting it with the addnode list above, you may need to update your list of nodes rather than using these.<BR><BR>
The two best ways to get a current node list are:<BR>

A) Copying the most recent list in the #nodes chat on our Discord server, OR...<BR>
B) Visiting [artax.mn.zone](http://artax.mn.zone) and clicking the icon next to 'ADDNODES:'. This will copy a small list of active nodes to your computer's clipboard. You can then paste that list directly in your .conf file.<BR>
<BR>
Credit: written by ihackcoinz and NinjaFoot