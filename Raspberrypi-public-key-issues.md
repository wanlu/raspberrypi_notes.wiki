Raspberrypi public key issues:

The following signatures couldn’t be verified because the public key is not available: NO_PUBKEY

 

Error:

GPG error: http://ftp.us.debian.org wheezy InRelease: The following signatures couldn't be verified because the public key is not available: NO_PUBKEY x0x0x0x0x0x0x0x0

Take note of the 16 digit key and place it into the following statement.

gpg --keyserver keys.gnupg.net --recv-key x0x0x0x0x0x0x0x0
gpg -a --export x0x0x0x0x0x0x0x0 | sudo apt-key add -

 

An alternative is to open a browser window to http://keys.gnupg.net/

And paste or type the key into the Submit box.

I found the server by:

sudo nano /home/pi/.gnupg/gpg.conf

It’s pretty much the only thing not commented out of the file

keys.gnupg.net

gpg is a feature of the apt-get system that guarantees the authenticity of servers for updating Debian.