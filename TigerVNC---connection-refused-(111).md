If you failed to connect to your TigerVNC server (mostly on Arch linux distributions) try to comment the "localhost" line in your "~/.vnc/config" file like:

session=xfce <br/>
geometry=1280x720 <br/>
#localhost <br/>
alwaysshared <br/>