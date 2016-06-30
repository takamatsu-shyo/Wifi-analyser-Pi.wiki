This is a WiFi analyzer based on Raspberry Pi and a WiFi dongle. After two steps, on-line scanning and off-line analysing, ESSID are dropped in Google Map. For security reason, a part of ESSID is masked but technically any information (`iwlist scan`) can be extracted by modified off-line analysis script.

In short, you will get like this.

![WiFi map](https://lh3.googleusercontent.com/xzVITbmkQQlyTELZkhKroEhpsMF0MR2mxf7CzmrKDlv84g84JwdjpjyJLoKZYX56AOtCasun7XkbP0hMWSiFGiouR5uwDOAApl00inXV1blw9IfIXSDTGlu8goQusIU_R4qAEridhOtXF6ZcA_ppJM_rI-nwKzXRY1-bQHGOwCF704YZ7mjqTmMqW_ouI6SzcJlnK7fBC2XfD4PxnwmeODgbz62Jgzzu0HdT-MULGyLVLGW6xDWo1YPmAHZA25oG9NOpIRDPA3VySRDQFdHkW9xflbdO3Vd_l-VHIiPPOEo0kZ3YUnL2eyIRXRkQdP3pLQctVUOcrJWGW0dFwW9IjkPxCu5aPoDLGnmm0MMWHS_L1wZBywd-wMT1g01cQUSMUpZv0_B7fLEaDxQFLAOhISnuf31EG0LmM5ofMpfqr6umyuzsFysHq89G0-fLpPYCRkW4wU4WI0pl1vx36aGSyo9h4bHBpttru2-3sC7MHLm0gNnJ2xh1AthRwzEeoJOlKpHLfPZbHNp4VTz1oaIe4zhWZl4jqEARBl7G_Vn5Emp8oxwL1qCIt7Zkx6VNcX67tP2-9OCR54z-80kwfqEvd_9k_Smrdc0=w1019-h473-no)
https://drive.google.com/open?id=1TacgweZSb1_Dr1nuRZAWz2uydWM&usp=sharing

### Table of contents

1. Setup the Pi for a dongle
2. Mobile app : GPS recorder
3. Shell scripts for recording
4. Location : Combination of two csv
5. Drawing on Google map


1. Setup the Pi for a WiFi dongle
--
![](https://lh3.googleusercontent.com/4B4lp7R50AQyJCD2N3wk_6Hd-1zXs3dFix6LoxO0XaVOkNOhJWCIZH0sg2pKlFq8rs-YUAHBO2CiGPlmfOkZlyl9PNQAu1a4UObfawFgS3IGPBNj6twQuuNMabENy27088ybxrQUynbSZ83yX9d9a8FCNdPOhQKpBpeOdf5QxWWIEQ-R5TrhZClPpdhjnb4R5xOznIIg4EpdMLPOMNjERcuXL5amFOIsibeFwff60zhaLx92jwJ3K6G1mtwwyrBPEqDe52e3AUXnINjeZVvjIvLUf3VzX2kqrX13E4saBtlyNX4QrpZbGpR1iFcVupwY6PYBMWr5OqaKTrq9edFnPbqPWOil7Qr81HAEv7NKw5zJCrHXyH2Wh9YekoWybqVZ2n0vpQqD-YeiYHfowi9RiSagjqT0jMxrz38JsiZjXyXGELLhF70rv9RqzUErKV4mbGMTjUqTLvemv4Aq7jJSC3dot8yidqOT5VcCo2ItrGe1LE9AF5ca1IbFzy4K13Wi2O6ipeG_IPz0BA9iGjHG1zhPrzeDNu0kYqUi2P2JGKsftXLPjKiu9ijFhPlAW7FsgiK0ImVe52OdPrWIox0nKw-tgaRu2_M=w640-h360-no)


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

![](https://lh3.googleusercontent.com/mivyDEqk3SqHzcaS9zg-czcv1KC3Q8zIrE9BTLG6124LqRr7oC_P8M2Kibqglm4obmKsvMbC6vaDDrO2iNwYrq19VolTVda_lRE2d5ADyYs82gV1kISgpEaiVm2QkuMcPIKoS4C6_U47_F-kJW311JYqbGKFTJ4ZTgWUJm644_cEAWQteru-pFl5GMpSP4qDF3JXQi8hn0QRlwfYa2DNEK_d2TsxmUL0w9Z0aew8S3J5StUQC81OQaMyV2tm5heTk-mxavj10GU9m9zHuIwGdebXcoyOnNao4pWiEBRFYaTb9uZCl97X2D7gVmMKdwTsFFQ2mJfimK1Z7O2KjZjoIhHvALLm_kr4RG3fcItfb5oLwhytb9-HexbFvsbd9BfbI4jfQImniRL_sJHV5znSxcT1kFnnHiTou3aQ07BwRi3vyhfY_naHRJQu9OAkaVDS6w28ibRONGMQgE6ghOdVc4jizNzHiCh_EkSnAWS-AIqhXwVZLDwjDAPjveToaXbXZORyiC_Sy-ffUjzy9pBcG6p2YjGU1KHKUDVsFY2yVxIM_7vGSyDTGE8Wb5coVaMJiyo-L8SMtzOWYViRHryWmFtO_2jxRds=w135-h240-no)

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
Geo location is inserted (Latitude and Longitude) to MAC address list. The location is calculated with comparing times from the mobile app and the Pi. Since the mobile app recorded time in ISO8601 format and the Pi in the epoch time, a Python script calculate geo location of middle point.

![](https://lh3.googleusercontent.com/lzhFpvfpmrlJFdmcj75MLosTx4bYezC1pSWTllnYdOYHT44AlD4diPNrnHLhLKlPqoxC9JAmj5pP47T5OGwHQkP4V1VIy8AeYKFsahnvQ76nhZr58L7egbRGBdKEsZzdT1Tdu2w64H1gMJmuAgHSlYWhWz7c6csXGko9RcVD5WIoJAW0SfeXcjRANg2wJJ2_l0OUZMR8teh_dY8SYs5KFROh2T53s02lXkGkFp3UnNQybEIO-61NZnjoY_nWnYDeTfSULOuxN7pT4jvkdKaIdS439c1nrUvOQPB9SNM_iijYb7ABmCay87kzvmldlxy4V2twWNLSM1LABjnqWTFsyeQEOIAS9AfJPkkImy6I3pwpVXsPEkVftVVITP8QyN0IulcqBUJsZpuMf7ilDsK4XvivOlrCLeU0G2ER-jR7JB_lxhJKT8EOg4ep0beEQ3VfxiXnPHo4Pl-9sM63fUSZiSDEudzu2qES7133fFb4F0_Hw8bq4oVF-vO_zImN59z2zF8Iep6QnBdhx0wCqnzgijEfViZBVT0lF-Co1En7Jl2PkMszg13EVPAAc0bIXz6w9fe3-2y6vq60dXngreVgx8-ELKrYqxU=w640-h480-no)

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