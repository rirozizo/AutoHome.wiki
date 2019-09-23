If the below walls of text are a bit confusing, please wait for the video so that everything is clear.

### AdafruitIO
* Create an AdaFruit IO Account [HERE](https://accounts.adafruit.com/)
* Go to [io.adafruit.com](io.adafruit.com)
* Create a new Dashboard. I chose to call it "Home Automation", you can call it whatever you want because this won't be related to any code.
* Create a new Block
* Select Toggle
* In the "Choose feed" screen, create a new feed and call it "MASTER". You'll use this switch to control the ability to change all other switches in your project.
* Name your block anything you want and hit create at the bottom right. By default, the text to turn the toggle on would be "ON", and "OFF" would turn the toggle off.
* Create a new Block
* Select Toggle
* In the "Choose feed" screen, create a new feed and call it something you'll use in your code to indicate a switch to control the equipment. I chose AC because I want to control my Air Conditioner
* Name your block anything you want and hit create at the bottom right. By default, the text to turn the toggle on would be "ON", and "OFF" would turn the toggle off.
* Create a new Block
* Select Indicator
* In the "Choose feed" screen, create a new feed and call it something you'll use in your code to indicate the status of the equipment. I chose AC_STATUS
* Name your block anything you want and hit create at the bottom right. Under conditions, set the parameter to "=" and set the text to turn the toggle on to "ON".
* Click on "AIO Key" and save the long randomly generated key in the file /raspberry pi/aiokey.txt  We will use this later on in the script to communicate with AdaFruitIO

### IFTTT (Optional)
* Create an IFTTT Account [HERE](https://ifttt.com/)
* Click on your profile, then click Create
* Click on the word "This"
* Search for "Google Assistant" and choose that
* Choose "Say a simple phrase"
* Customize what you would want to say to trigger the toggle in AdaFruitIO. I chose "Turn bedroom AC On" and made it reply "Bedroom AC has been turned on"
* Click on the word "That"
* Choose "Send data to Adafruit IO"
* Choose your feed name
* Input the data you want to send to AdaFruit's feed. I chose "ON" as data

Now you can turn your device On via the Google Assistant

* Click on your profile, then click Create
* Click on the word "This"
* Search for "Google Assistant" and choose that
* Choose "Say a simple phrase"
* Customize what you would want to say to trigger the toggle in AdaFruitIO. I chose "Turn bedroom AC Off" and made it reply "Bedroom AC has been turned off"
* Click on the word "That"
* Choose "Send data to Adafruit IO"
* Choose your feed name
* Input the data you want to send to AdaFruit's feed. I chose "OFF" as data

Now IFTTT communicates with AdaFruitIO via your commands sent to Google Assistant :)
### Raspberry Pi
This section will contain everything you need to know to program the Raspberry Pi to work with AdaFruit and the Relay so we can achieve what we want to do