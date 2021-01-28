This guide uses [**ConBee II**](https://phoscon.de/en/conbee2) Zigbee USB gateway and [deCONZ](https://phoscon.de/en/conbee2/install) application.

1. Establish a connection with your Thermostat   

![ota_update_1](https://user-images.githubusercontent.com/19816049/105398961-4075ba00-5c23-11eb-9abd-9a8184405b5c.png)

2. Go to **Plugins** menu and select **STD OTAU Plugin**. This enables OTAU plugin.    

![ota_update_2](https://user-images.githubusercontent.com/19816049/105398965-410e5080-5c23-11eb-8ca8-ad923f7eb066.png)

Then you can switch to its tab (highlighted).   

![ota_update_3](https://user-images.githubusercontent.com/19816049/105398966-410e5080-5c23-11eb-9f2b-93cad2df43ad.png)

3. Choose your thermostat device in list below (on image it is device ending with F716F address), browse for your wanted **OTAU file** and click **Update**.   

![ota_update_4](https://user-images.githubusercontent.com/19816049/105398968-410e5080-5c23-11eb-9f4d-92047add0d8a.png)

4. Wait until the update finishes (on default settings of 25ms packet spacing it takes around two hours).
 
![ota_update_5](https://user-images.githubusercontent.com/19816049/105398953-3fdd2380-5c23-11eb-8354-2856328aa757.png)

5. Device then should restart itself and boost button should start flashing red. This means that firmware update is being applied. Usually it takes a few minutes.

![ota_update_6](https://user-images.githubusercontent.com/19816049/105848410-3830cc80-5fdf-11eb-94d5-5d40830e3226.png)





