## Enable networking

Networking requires a future version of Showmewebcam. Please stay tuned. We'll change this page whenever it is available.

### On Linux and Mac

- Place a file named `enable-usb-network` in the `/boot` partition.

- You need to set up a *link-local* IPv4 address for the host computer. 

- If you use Linux, also remember to install `avahi`.

- You should be able to SSH to the Pi by issuing this command `ssh -o StrictHostKeyChecking=no  -o UserKnownHostsFile=/dev/null root@piwebcam.local`.

- Alternatively, add this entry to your `~/.ssh/config`, then you'll be able to do `ssh pwc`:

```
Host pwc
    HostName piwebcam.local
    User root
    StrictHostKeyChecking no
    UserKnownHostsFile /dev/null
```

### On Windows

- Due to some interaction of showmewebcam with Windows that we do not yet understand, you need to disable the webcam functionality for the networking to work. Place a file named `disable-webcam` in the `/boot` partition.

- Place a file named `enable-usb-network` that has only the word `RNDIS` in the `/boot` partition.

- You should be able to SSH to the Pi by issuing this command `ssh -o StrictHostKeyChecking=no root@piwebcam.local` on the command prompt.

## Things that you can do

- You can sftp files from and to the webcam.