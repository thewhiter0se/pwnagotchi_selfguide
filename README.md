# pwnagotchi_selfguide
Step by step process of pwnagotchi installation

Ingredients:
SD Card
DATA USB Connector (Make sure the USB can transmit data and now just charge)
Pwnagotchi (Hopefully you've been able to solder or piece one together)
RNDIS Gadget installed into your computer

Download any image file that satisfies your needs. 
These images can be found through github, but if you would like a more streamlined resource, use <a href="https://pwnagotchi.org/">https://pwnagotchi.org/</a>

After you have downloaded the image use balenaEtcher or any other software capable of flashing the image into a micro SD card.<br>
<br>
Once you have flashed the image onto the SD card, plug the SD card into the pwnagotchi.<br>
<br>
Turn on and plug into your laptop or PC.<br>
Open network connections and look for a RNDIS Gadget connection.<br>
Right-Click for properties, Scrolls down and double-Click IPv4, input the following information:<br>
<br>
Check - "Use the following IP address:"
IP address: 10.0.0.1<br>
Subnet mask: 255.255.255.0<br>
Default gateway: 10.0.0.1<br>
<br>
Check- "Use the following DNS server addresses:" <br>
Preferred DNS server: 8.8.8.8<br>
<br>
(Optional: Rename the connection, beware if you disconnect and it no longer shows. If that happens, go to device manager, click network adapters, at the top menu click view + view hidden devices. This helps if you want to rename a device that has already taken a name.)<br>
<br>
Now open powershell or a terminal to ssh into the pwnagotchi<br>
<br>
Type:<br> "ssh pi@10.0.02"<br>
default-password: "raspberry"<br>
<br>
(Note: if you are receiving an error REMOTE HOST IDENTIFICATION HAS CHANGED! Look into your users folder and find the ".ssh" folder. Delete the key in there that is conflicting with the pwnagotchi. Be extra careful if you have multiple .ssh keys.)<br>
<br>
I advise you to change the password for security purposes.<br>
<br>
Type:<br> "passwd"<br>
Input default-password<br>
Input new-password<br>
<br>
Now input:<br>
sudo nano /etc/ssh/sshd_config<br>
scroll to find #PermitRootLogin prohibit-password<br>
Delete the "#" and "prohibit-password"<br>
Add yes to the end of PermitRootLogin yes<br>
End result: "PermitRootLogin yes"<br>
Save changes<br>
<br>
Next step you will need to check the "config.toml" file.<br>

Now input:<br>
sudo nano /etc/pwnagotchi/config.toml<br>
<br>
Edit the file to look like this:<br>
main.name = "pwnagotchi"<br>
main.lang = "en"<br>
main.whitelist = [<br>
  "EXAMPLE_NETWORK",<br>
  "ANOTHER_EXAMPLE_NETWORK",<br>
  "fo:od:ba:be:fo:od",<br>
  "fo:od:ba"<br>
]<br>
<br>
ui.display.enabled = true<br>
ui.display.type = "waveshare_3" #Change this to match your screen<br>
ui.display.color = "black"<br>
ui.fps = 1<br>
<br>
ui.web.username = "pwnagotchi"<br>
ui.web.password = "pwnagotchi"<br>
<br>
Now this should be what your file looks like. Edit "pwnagotchi" to your desired username or password for the webui. <br>
<br>
Do not restart the pwnagotchi too soon!<br>
