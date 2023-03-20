### Welcome to the MQTTRoonIntegration wiki!

Explanation of how to integrate MQQT with Roon

This file is still work in progress!

Adapted from: [Installing Mosquitto on DietPi](https://www.richardn.ca/posts/InstallingMosquittoOnDietPi/)

Log into the DietPi server.

Install Mosquito MQTT on Dietpi through the DietPi Software installation process.

When done:

`cd /etc/mosquitto`

`nano mosquitto.conf`

Enter the following text:

    # Place your local configuration in /etc/mosquitto/conf.d/
    #
    # A full description of the configuration file is at
    # /usr/share/doc/mosquitto/examples/mosquitto.conf.example
    user mosquitto
    max_queued_messages 200
    message_size_limit 0
    allow_zero_length_clientid true
    allow_duplicate_messages false
    listener 1883
    autosave_interval 900
    autosave_on_changes false
    persistence true
    persistence_file mosquitto.db
    allow_anonymous false
    password_file /etc/mosquitto/passwd

Stop the mosquito service:

`systemctl stop mosquitto`

Create a user:

`sudo mosquitto_passwd -c /etc/mosquitto/passwd <username>`

Replace <username> with a name of your choice. Here I assume you use the user name "dietpi"

You will be asked to create and confirm the password.

Restart the mosquitto service:

`sudo systemctl daemon-reload`
`sudo systemctl enable mosquitto`
`sudo systemctl start mosquitto.service`

Now open Roon, navigate to extensions and click on the Extension Manager.

There you choose to install the Roon MQTT Extension.

For the user name, use the user name that you just created. The same for the password. Then confirm.

The Roon Mosquitto Extension should now be running.
