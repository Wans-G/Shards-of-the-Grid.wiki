For local testing of the redis server, it may fail to start because the port is already in use. Try to stop any existing reddis server using:

`sudo systemctl stop redis`

then sun

`redis-server`