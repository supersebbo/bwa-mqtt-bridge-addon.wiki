1. Follow the instructions at https://developers.home-assistant.io/docs/add-ons/tutorial at the very top (before step 1) to ensure you have file-system access to your HA instance.
2. Copy/clone the files in this repo to the /addons/bwa-mqtt-bridge directory on your HA instance (make the dir if it's the first time).
3. Go to the Add-on Store in Home Assistant (Settings->Add-Ons->Add-On Store (Bottom Right)) and click the BWA MQTT Bridge addon from the local addons section - you may need to 'Check for updates' from the top right menu to refresh the list.  If it doesn't show up - you've done something wrong in the steps above - verify.

![image](https://github.com/supersebbo/bwa-mqtt-bridge-addon/assets/29370445/a8ca5108-aee2-43a5-ac0b-40a00c2b0289)

4. Click the Install Button on the addon.

![image](https://github.com/supersebbo/bwa-mqtt-bridge-addon/assets/29370445/44d2ef4c-efce-4b43-82dc-e6e6e9fab300)

5. WAIT patiently for the addon to build, this will take quite a while as it has to pull a lot of dependecies for Ruby and install them.  Keep this tab open so you can see when it finishes (the spinner will stop spinning).  Up to 20 minutes in some cases depending on the power of your HA system.
 
![image](https://github.com/supersebbo/bwa-mqtt-bridge-addon/assets/29370445/78b8d98d-36d4-44f3-9486-0c1103d1fae8)

6. Once the installation completes it will take you to the add-on control page (if not, navigate here from Settings->Addons->BWA MQTT Bridge)

![image](https://github.com/supersebbo/bwa-mqtt-bridge-addon/assets/29370445/2863f016-77a6-4fbc-91c0-7d38dec36563)

7. Click the Configuration tab and enter the IP and Port of your RS485-Wifi Bridge.  Don't forget to click Save.

![image](https://github.com/supersebbo/bwa-mqtt-bridge-addon/assets/29370445/8b56bbc6-0a45-48e2-ad76-c228c9b7ca43)

8. Go back to the Info tab and 'Start' the addon. 
9. Go to the Log tab and verify the addon started, you should see the following (CAUTION - currently contains MQTT password for debugging purposes)

![image](https://github.com/supersebbo/bwa-mqtt-bridge-addon/assets/29370445/a2ef0cec-262d-4afe-8a27-25d9b234db26)

10. If this was all successful, go to the Devices page of your MQTT Integration (Settings->Devices & Services->MQTT->Devices)

![image](https://github.com/supersebbo/bwa-mqtt-bridge-addon/assets/29370445/6f6b3f7b-c010-455c-adfb-7352fdc23ae5)

11. In the devices list you should find your Balboa Spa listed (provided you have Discovery enabled - not covered in this wiki). 

![image](https://github.com/supersebbo/bwa-mqtt-bridge-addon/assets/29370445/10a6786c-9ad7-467e-aba5-b4472cb719fc)

12. Your spa sensors and controls will be here. 

![image](https://github.com/supersebbo/bwa-mqtt-bridge-addon/assets/29370445/a76aa006-fb9a-4b4b-b971-e3f0c0fb047b)




