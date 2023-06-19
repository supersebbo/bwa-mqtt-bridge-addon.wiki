Now you have your Elfin Device physically installed and powered, you need to setup the Wifi options to join it to your home network. 

1. Power on the Elfin (check the lights on the port are active)
2. Use a device that you can physically locate near the Elfin for the next few steps. 
3. From new/factory default the Elfin device runs it's own Wifi network to connect and configure. Open your device Wifi settings and find the Elfin network it will be named something like `EW11_D650`.  You may get some warnings about the connection not having internet access, this is fine and expected. 
4. Open a browser and enter the URL: `10.10.100.254`.  If this does not work, verify the Elfin is powered, verify your device is on the Elfin network, if it still fails reset the Elfin. 
5. Login to the Elfin web UI with the default username `admin` and password `admin`.
6. Navigate to the `System Settings` section from the left menu. 
7. In the Wifi Settings section set the WiFi mode to STA, enter the SSID and Network Key of your preferred Wifi Network.  DOUBLE CHECK these entries (you can reveal the network key by clicking the eye icon). Getting the settings wrong at this step can make your Elfin inaccessible. 
![image](https://github.com/supersebbo/bwa-mqtt-bridge-addon/assets/29370445/1d88ba3e-b905-4a26-8c57-52ba0ed7b5ab)
8. In the WAN settings section either select DHCP to automatically get an IP from your router or turn DHCP off to manually set the IP.
9. Click `Submit` at the bottom of the setting page. 
10. Navigate to `Others` from the left menu and click the `Restart` button. 

STOP.  Before moving on to the next section, check your work. 

1. Your Elfin should now be on your home WiFi network.  So switch the device you are using back to this network. 
2. If you used DHCP you need to discover the IP of the Elfin as assigned by your Router.  You can do this from you router's DHCP leases page (beyond the scope of this Wiki) or by pinging the device name which is `EW11` by defualt. If you set a static IP, you already know the address.
![image](https://github.com/supersebbo/bwa-mqtt-bridge-addon/assets/29370445/9b9f2349-b873-41d4-ab4d-38d8aed1d22e)
3. Enter the new Eflin IP into your browser, it should take you to the same login page from Step 5.
4. If you can access this Elfin Web UI, congratulations, you have successfully completed Step 2.

Move on to Step 3. 

