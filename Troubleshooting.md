### P2P stopped to work after OS upgrade
On Linux, if kernel was upgraded to a newer version reboot is required. 
On Windows updated might be required too after some updates, but not always.

### On Windows, I see that container is READY in control-center, but when I click SSH I'm getting `Connection timeout` message
This may happen if you have OpenVPN software installed (or other software that works with TUNTAP interfaces on your machine). Currently there is no proper workaround for this, except disabling OpenVPN