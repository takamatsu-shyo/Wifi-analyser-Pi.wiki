This is a WiFi analyzer based on Raspberry Pi and a WiFi dongle. After two steps, on-line scanning and off-line analysing MAC addresses are dropped in Google Map. For security reason, a part of the address is masked but technically any information (`iwlist scan`) can be extracted by modified the off-line analysis script.

In short, you will get like this.

![WiFi map](https://raw.githubusercontent.com/takamatsu-shyo/Wifi-analyser-Pi/master/image/screenshot_map.png)

https://drive.google.com/open?id=1TacgweZSb1_Dr1nuRZAWz2uydWM&usp=sharing

### Table of contents

1. Setup the Pi for a dongle
2. Mobile app : GPS logger
3. Shell scripts for recording
4. Location : Combination of two csv
5. Drawing on Google map
6. What's next?


1. Setup the Pi for a WiFi dongle
--
![gadgets](https://raw.githubusercontent.com/takamatsu-shyo/Wifi-analyser-Pi/master/image/gadgets.jpg)


### Driver

OS is Raspbian Light. Some dongle need to install drivers and my choice "TL-WN722N" is also. Then I followed a post.

Install:
`sudo apt-get update && apt-get install firmware-atheros`

Check:
`modprobe ath9k_htc` , `iwconfig`

### Config

Then edit `/etc/network/interfaces` to setup WiFi interface.

````
# my WiFi device
auto wlan0
iface wlan0 inet dhcp
wireless-essid [ESSID]
wireless-mode [MODE]
````

and set WPS passphrase

````
$ wpa_passphrase myssid my_very_secret_passphrase
````

http://stackoverflow.com/questions/17472941/tp-link-tl-wn722n-driver-for-debian7
https://wiki.debian.org/WiFi/HowToUse#Command_Line

2. Mobile app : GPS logger
--
I chose "GPS Logger for Android" for geo location recording. I just simply logged to .csv and smoothly send data to Google Drive. In my case maximum frequency was once in 8 sec.

![Mobile](https://raw.githubusercontent.com/takamatsu-shyo/Wifi-analyser-Pi/master/image/screenshot_mobile.png)

http://code.mendhak.com/gpslogger/

3. Shell scripts for recording and processing
--
Basic strategy is saving output from `sudo iwlist scan` to files. After that, files are processed with a shell script (essidExtract_mac.sh) to extract desired information (ex. MAC Adress)to a .csv file.

### List of Accesspoints

As well as embedded system, an infinite loop execute the command `sudo iwlist scan` continuously then stored every output to a file with naming Epoch time. Frequency was around once per 15 sec.

#### loop.sh

```bash

#!/bin/bash

## check disk space ##
diskUse=$(df -H | grep root | awk '{ print $5}' | cut -d'%' -f1 -)

while(($diskUse &amp;amp;lt; 30)) ## limit disk use under 30%
do
    diskUse=$(df -H | grep root | awk '{ print $5}' | cut -d'%' -f1 -)
    echo &amp;amp;quot;Disk Use&amp;amp;quot; $diskUse &amp;amp;quot;%&amp;amp;quot;
    ./apList.sh
    sleep 5 # for command and control
done

```
#### apList.sh

```bash
#!/bin/bash

## date format ##
NOW=$(date +"%F")
NOWT=$(date +"%s")

## path ##
PATH="./$NOW"

## make a directory ##
if [[ ! -d "$NOW" ]];
then
/bin/mkdir $NOW
fi

## output ##
/sbin/iwlist wlan0 scan > ./$NOW/$NOWT

```

### Extraction

Just a shell script to process all files in a directory then output a .csv file which is list of MAC addresses.

#### extract_mac.sh

``` bash
#!/bin/bash

directory=$1
sDirectory=$directory*
wFile=$directory"wifiList"

echo "$directory"
echo "$sDirectory"
echo "$wFile"

echo "epoch,address,"> ./$wFile

for file in $sDirectory
do
 echo ${file/$directory/}| tr '\n' ','s >> ./$wFile
 less $file | grep Address | awk '{print $5}' | tr '\n' ','s >> ./$wFile
# less $file | grep Signal | awk '{print $3}'| cut -b 7-9 | tr '\n' ','s >> ./$wFile
# less $file | grep ESSID | sed 's/                    ESSID:"//' | sed 's/"//' | tr '\n' ','s >> ./$wFile
 echo '' >> ./$wFile
done
```


4. Location : Combination of two csv
--
Because I don't have a GPS module for the Pi but almost every mobile phone have it. So this part explains how to append geo location recorded by the mobile app to the MAC address list.

![insert](https://raw.githubusercontent.com/takamatsu-shyo/Wifi-analyser-Pi/master/image/insert.png)

Geo location is inserted (Latitude and Longitude) to MAC address list. The location is calculated with comparing times from the mobile app and the Pi. Since the mobile app recorded time in ISO8601 format and the Pi in the epoch time, a Python script calculate geo location of middle point.

5. Drawing on Google map
--
Google map draw data from Google drive. Steps are followings.
Google Map > (Menu@Left Top) > Your places > MAPS > CREATE MAP > Import > Google Drive > "choose your .csv"...

6. What's next?
--
Wifite? Aircrack-ng? Well, my original motivation was finding IoT devices thus target was IEEE 802.15.4 or ZigBee signal. I hope see you again with advanced version.

I have some bonus links for those who want to move straight forward.

* http://lewiscomputerhowto.blogspot.jp/2014/06/how-to-hack-wpawpa2-wi-fi-with-kali.html
* http://www.kalitutorials.net/2014/06/hack-wpa-2-psk-capturing-handshake.html
