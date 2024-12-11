For local testing of the redis server, it may fail to start because the port is already in use. Try to stop any existing reddis server using:

`sudo systemctl stop redis`

then sun

`redis-server`

It should print something like this:
![image](https://github.com/user-attachments/assets/9c540a09-1543-4448-b3b6-2c4d416a5676)

