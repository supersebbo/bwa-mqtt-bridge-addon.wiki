Now you have the Elfin serial connection working, it is time to bridge the Serial data over to a TCP server so it can be accessed by Home Assistant and other services. 

1. Open the Elfin Web UI and login. 
2. Navigate to the `Communication Settings` page from the left menu. 
3. Setup the Communication Settings as follows (you can change the `Local Port` to be whatever you like but keep a note of it). 
![image](https://github.com/supersebbo/bwa-mqtt-bridge-addon/assets/29370445/09caaef4-fd31-463f-93e8-3e117faf0a0c)
4. Don't forget to click `Submit` if you change any settings. 
5. Navigate to the `OTHERS` page from the left menu and `Restart` the device. 

STOP.  Before moving to the next section, check your work. 

1. The best way to test the TCP connectivity is from Home Assistant itself, this verifies end-to-end connectivity from the Elfin to HA. 
2. You will need Terminal access to your HA instance to do this.  Follow [this guide](https://www.dealntech.com/connect-home-assistant-ssh/) to install the `Terminal & SSH` add-on.  You do not NEED to setup the password or keys as you can just use the Terminal app via ingress (second part of the tutorial titled `How to Connect With SSH Directly Via Home Assistant`).  You simply need to enable the 'Show in Sidebar' slider, you will then get a `Terminal` option in the HA sidebar (refresh browser if you don't see it) which will allow you a simple console interface. 

![image](https://github.com/supersebbo/bwa-mqtt-bridge-addon/assets/29370445/0e5d50a3-c717-42da-99b1-c922d39c28d7)

3. Open the `Terminal` option from the Sidebar. 
4. First do a ping test to ensure Home Assistant can communicate with your Elfin Device `ping IP_ADDRESS_OF_ELFIN` 
If you see 'bytes from' responses, the test passes. 

![image](https://github.com/supersebbo/bwa-mqtt-bridge-addon/assets/29370445/140dae23-55db-4707-ab6f-521b2fadb1a2)

If you don't see anything, then this test has failed (you can use `CTRL+C` to exit ping and will get a 100% loss result:

![image](https://github.com/supersebbo/bwa-mqtt-bridge-addon/assets/29370445/c0428965-907d-48c7-af31-7331fc3ab723)

If this test fails - then you need to think about all things network:
 - Is HomeAssistant on the same network/subnet as the Elfin?
 - If not is there a firewall blocking access?
5. If the Ping test is successful now we just need to verify the connectivity to the TCP server on the Elfin (as this uses a different port).  In the same Terminal window enter the command: `nc -v YOUR_ELFIN_IP YOUR_ELFIN_PORT`
If the test is successful you should see some gibberish data filling the terminal screen (because nc doesn't undersand what data it is receiving it trys to represent as ASCII) 

![image](https://github.com/supersebbo/bwa-mqtt-bridge-addon/assets/29370445/a4edd93b-813a-486e-9a9a-e3fda98fa0b4)

If the nc command quits with no output, the test has failed. If the ping test above was working, this is almost certainly a firewall blocking the TCP port of the Elfin. 

Congratulations, if you got data from the `nc` command you can now move on to the final step, installing the Home Assistant Add On. 
