# The 0.2.0 upgrade
The 0.1.0 daq software fixes a critical bug in which some packets were being replaced by earlier packets. Additionally, the 0.2.0 release enables unambiguous use of the 4 io channels via channel ids 1-4. There were also a few logic issues in the data server that introduced timing uncertainties between io channels that has now been fixed. Finally, this implements a more comprehensive and extendable data-server messaging format that is used by larpix-control v2.3.0.

**Note:** *You must upgrade to larpix-control v2.3.0 if you want to make use of this upgrade!*

**Also note:** There is still a bug in the daq system that occasionally produces doubled packets in the data server datastream. I have deemed it low-priority for the short term, since it doesn't appear to introduce any issues in the interpretation of data (you'll just need to filter these out).

## To install:

 0. turn on the daq board and check connectivity
```
ping <daq board address>
```

 1. clone this repo on the host system (whatever you use to ssh into the board)
```
git clone https://github.com/larpix/liblarpix_V4.1.git
```

 2. copy upgrade files to daq board
```
scp -r liblarpix_v4.1/firmware/* ubuntu@<daq board address>:~/
rm -r liblarpix_v4.1
```

 3. login to the daq board
```
ssh ubuntu@<daq board address>
```

 4. move udev rules to system files
```
sudo cp -r system_files/etc /
```

 5. recompile uart64 driver (ignore the warnings)
```
cd ~/DriversWork/uart64n/
make
```

 6. recompile the data and command servers (there should be no errors)
```
cd
. compile
```

 7. restart
```
sudo reboot
```

