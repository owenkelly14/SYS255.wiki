The first step is to configure the DCHP so that it is on the LAN and not the WAN

next we can power on and log in with the default credentials

then we use nmtui to access this page and configure the network

<img width="606" height="541" alt="image" src="https://github.com/user-attachments/assets/e28640e9-5bf2-436e-99b1-12e4db9f99b0" />

After configuring the network we go to change the host name

We then set up a new user. Be sure to use sudo to gain permission to do so 

<img width="926" height="365" alt="image" src="https://github.com/user-attachments/assets/8493aabe-bf74-4633-bc42-d3f350ca9315" />

after setting up the user, we add it to the administrators group using the command usermod -aG wheel owen.kelly-dhcp01

IMPORTANT NOTE!!!!: THE NAME FOR THE AD01 IS ad01-owenkelly NOT ad01-owen.kelly

# Monitor system resources (CPU, memory, processes)
top

# Show sizes of files and folders in current directory (human-readable)
du -sh *

# Secure a sensitive file (read/write only for the owner)
chmod 600 filename


