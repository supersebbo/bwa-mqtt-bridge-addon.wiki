Now your Elfin is connected to your home Wifi, you need to configure the Serial connection to the Balboa system. 

1. Open the IP address of your Elfin device in your browser and login (problems? [Go Back to Step 2](https://github.com/supersebbo/bwa-mqtt-bridge-addon/wiki/Step-2:-Setup-the-Elfin-Device-WiFi-Connection)). 
2. Navigate to the `SERIAL PORT SETTINGS` page from the left menu. 
3. Set the Serial Port Settings as follows:
![image](https://github.com/supersebbo/bwa-mqtt-bridge-addon/assets/29370445/5bd4c729-463a-4041-99d6-2912a86329d2)
4. Most of these are the default options.  If you change anything, don't forget to click `Submit` at the bottom. 
5. Navigate to the `OTHERS` page from the left menu and `Restart` the device. 

STOP.  Before moving onto the next section, check your work. 

1. Open the Eflin Web UI again. 
2. Navigate to the `Status` Page (home page).
3. Look at the `Serial Port State` section.  You should see some Received Bytes and Received Frames counters here, these should be non-zero and should be steadily incrementing. 
![image](https://github.com/supersebbo/bwa-mqtt-bridge-addon/assets/29370445/e45d096a-0dc6-413f-a4b6-7faed7959c8c)

If they are not incrementing, try performing some actions on your Spa System like turning the pumps on/off this should always send some data. If you see zero values here or nothing incrementing, go back to Step 1 and verify all of your wiring and connections - repeat the initial steps until you see this working. 

Congratulations you've completed Step 3, move on to Step 4. 