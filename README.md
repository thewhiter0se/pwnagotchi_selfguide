# pwnagotchi_selfguide
Step by step process of pwnagotchi installation

Ingredients:
SD Card
DATA USB Connector (Make sure the USB can transmit data and now just charge)
Pwnagotchi (Hopefully you've been able to solder or piece one together)
RNDIS Gadget installed into your computer

Download any image file that satisfies your needs. 
These images can be found through github, but if you would like a more streamlined resource, use <a href="https://pwnagotchi.org/">https://pwnagotchi.org/</a>

After you have downloaded the image use balenaEtcher or any other software capable of flashing the image into a micro SD card.

Once you have flashed the image onto the SD card, plug the SD card into the pwnagotchi.

Turn on and plug into your laptop or PC.
Open network connections and look for a RNDIS Gadget connection.
Right-Click for properties, Scrolls down and double-Click IPv4, input the following information:

Check - "Use the following IP address:"
IP address: 10.0.0.1
Subnet mask: 255.255.255.0
Default gateway: 10.0.0.1

Check- "Use the following DNS server addresses:" 
Preferred DNS server: 8.8.8.8

(Optional: Rename the connection, beware if you disconnect and it no longer shows. If that happens, go to device manager, click network adapters, at the top menu click view + view hidden devices. This helps if you want to rename a device that has already taken a name.)

Now open powershell or a terminal to ssh into the pwnagotchi

Type:<br> "ssh pi@10.0.02"
default-password: "raspberry"

(Note: if you are receiving an error REMOTE HOST IDENTIFICATION HAS CHANGED! Look into your users folder and find the ".ssh" folder. Delete the key in there that is conflicting with the pwnagotchi. Be extra careful if you have multiple .ssh keys.)

I advise you to change the password for security purposes.

Type:<br> "passwd"
Input default-password
Input new-password
<br>
Now input:
sudo nano /etc/ssh/sshd_config
scroll to find #PermitRootLogin prohibit-password
Delete the "#" and "prohibit-password"
Add yes to the end of PermitRootLogin yes
End result: "PermitRootLogin yes"
Save changes
<br>
Next step you will need to check the "config.toml" file.

Now input:<br>
sudo nano /etc/pwnagotchi/config.toml
<br>
Edit the file to look like this:<br>
main.name = "pwnagotchi"
main.lang = "en"
main.whitelist = [
  "EXAMPLE_NETWORK",
  "ANOTHER_EXAMPLE_NETWORK",
  "fo:od:ba:be:fo:od",
  "fo:od:ba"
]

ui.display.enabled = true
ui.display.type = "waveshare_3" #Change this to match your screen
ui.display.color = "black"
ui.fps = 1

ui.web.username = "pwnagotchi"
ui.web.password = "pwnagotchi"
<br>
Now this should be what your file looks like. Edit "pwnagotchi" to your desired username or password for the webui. 

Do not restart the pwnagotchi too soon!
