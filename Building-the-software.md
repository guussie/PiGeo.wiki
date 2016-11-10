###Create a dedicated email address

Resource: [Adafruit](https://learn.adafruit.com/raspberry-pi-e-mail-notifier-using-leds/overview)

This address needs to be specific for your device. So if your name is John and this is your first RPi device, you could create an email address:

    john_RPi_1@gmail.com

###Prepare Python

    sudo apt-get install python-dev
    sudo apt-get install python-pip
    sudo pip install feedparser
    sudo easy_install -U distribute

###Using pagekite

Create an account on www.pagekite.net

Install on Raspberry Pi:

     curl -s https://pagekite.net/pk/ | sudo bash

Edit the configuration file:

     sudo nano .pagekite.rc

Enter the name of your kite as well as the secret key

Then run the kite:

     pagekite.py mykitename.pagekite.me

Now you have access to the player from outside your network:

     mykitename.pagekite.me

To switch off the player from outside your network, issue the following command:

     curl http://mykitename.pagekite.me/myapp/mediaplayer/setStandbyMode?value=true

Security:

You can add a user name and password to the web page by issuing the following command:

     pagekite.py 80 mykitename.pagekite.me +password/user=foo

Where "user" is the user name and "foo" the password.

You can then access this page directly using the following url:

     http://user:foo@mykitename.pagekite.me

