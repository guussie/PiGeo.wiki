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

     sudo nano /etc/apt/sources.list

Edit the file by adding this one:

     deb http://pagekite.net/pk/deb/ pagekite main | sudo tee -a /etc/apt/sources.list

Add the PageKite packaging key to your key-ring
     sudo apt-key adv --recv-keys --keyserver keys.gnupg.net AED248B1C7B2CAC3

Update the package

     sudo apt-get update

Install pagekite !

     sudo apt-get install pagekite

Edit the systems startup file with your configuration settings

(Source: [https://pagekite.net/wiki/Howto/GNULinux/ConfigureYourSystem/](https://pagekite.net/wiki/Howto/GNULinux/ConfigureYourSystem/))

     sudo nano /etc/pagekite.d/10_account.rc

Replace "NAME.pagekite.me" with the name of one of your pagekites

Replace "YOURSECRET" with the shared secret value from pagekite.net/home/

Remove the line "abort_not_configured" and the comment above it.

     sudo cp /etc/pagekite.d/80_httpd.rc.sample /etc/pagekite.d/80_httpd.rc

Start/Restart page kite:

     sudo invoke-rc.d page kite restart

Now you have access to the player from outside your network:

     mykitename.pagekite.me

To switch off the player from outside your network, issue the following command:

     curl http://mykitename.pagekite.me/myapp/mediaplayer/setStandbyMode?value=true

     sudo reboot

##Security (this is not working properly at this stage):

You can add a user name and password to the web page by issuing the following command:

     pagekite.py 80 mykitename.pagekite.me +password/user=foo

Where "user" is the user name and "foo" the password.

You can then access this page directly using the following url:

     http://user:foo@mykitename.pagekite.me

