[Intellij Ultimate](https://www.jetbrains.com/idea/) is my IDE of choice and it is very versatile. One useful feature is the Python plugin which enables Intellij to process Python projects and provide rapid deployment to a remote server for execution and remote debugging.

Here's how to get it set up. 

#### Ensure the RPi is configured for running the emulator

[Use these instructions](https://github.com/bitcoin-solutions/mbhd-hardware/wiki/Trezor-on-Raspberry-Pi-from-scratch) to get your RPi ready for Trezor emulation.

#### Add Python plugin

Install the Python plugin into Intellij using the standard method. Use Settings | Plugins | Browse repositories | "Python".

#### Add Python SDK to your project

* Select project settings
* Select Platform Setting | SDKs | Add New SDK | Python SDK
* Select local Python (2.7.1)
* Wait for configuration to complete

#### Configure remote deployment to the RPi

* Select "Remote...."
* Fill in the RPi IP address, username ("pi") and password ("raspberry")
* Click "Test connection" shows "Sucessfully connected"
* Click "OK" - Intellij uploads helper libraries to RPi via SFTP

#### Add RPi to the Deployment list

* Select Settings | Deployment 
* Add deployment "Trezor"
* SFTP host: 192.168.0.1 (or whatever the IP address of the RPi is)
* Port: 22
* Root path: /home/pi
* User name: pi
* Auth type: Password
* Password: raspberry (or whatever you've changed it to)
* Save password: Ticked
* Click Test SFTP Connect to verify

#### Add key bindings to speed up uploads

* Use Settings | Keymap to bind CTRL+U to "Deployment upload"

Now each time you make a change to a local Python file, clicking CTRL+U will trigger the upload process that will log in to the RPi, SFTP the file to the appropriate location (e.g. `~/trezor-emu/rpi-serial.sh`) saving you a lot of time with keeping the remote and local in sync.

#### Test it out

Try making a change to a file, say adding a `print "Hello"` to the `/trezor/__init__.py` file `main` method (observing the same indentation). Use CTRL + U, then open a normal terminal on to the RPi and run the `sudo ./rpi-serial.sh` script. If you're careful you'll see your new message appear. Try flipping back and forth between your Intellij environment and the RPi and you'll see near instant updates on restarting the script.