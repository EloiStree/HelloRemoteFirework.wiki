# Hello HC 06
[Quick Hello](https://github.com/EloiStree/2018_11_12_GearInfo/wiki/Bluetooth_HC_06)  

![Default Alt](Image/t3exuhrzy5vzx6ybbrrzy8b8guflli52.PNG)


## Not to miss
- [Getting Stated With HC 06](http://forcetronic.blogspot.com/2014/08/getting-started-with-hc-06-bluetooth.html)
- [PDF GUuide 2BT](http://homepages.ihug.com.au/~npyner/Arduino/GUIDE_2BT.pdf)
- [Bluetooth Electronics](https://play.google.com/store/apps/details?id=com.keuwl.arduinobluetooth&rdid=com.keuwl.arduinobluetooth)
- [Buy HC06](https://www.amazon.co.uk/HC-06-Wireless-Bluetooth-Transceiver-Module-as-shown/dp/B01DXBJXIC/ref=as_li_ss_tl?ie=UTF8&qid=1524437339&sr=8-1&keywords=HC-06+(JY-MCU)&linkCode=sl1&tag=davidjwatts04-21&linkId=09648aaee24dbf049cc4ac74be1bfdb4)
- [Unity Android & Microcontrollers](https://assetstore.unity.com/packages/tools/input-management/android-microcontrollers-bluetooth-16467)


# Looking For
[Youtube Research: HC 06](https://www.youtube.com/results?search_query=hc+06)


## Start guide

### HC 06
 https://youtu.be/ZdvKh3c_yoQ
  
![HC 06](Image/HC06Controller.png)

http://forcetronic.blogspot.com/2014/08/getting-started-with-hc-06-bluetooth.html

## Step 1: Hardware connection
### David Watts
[![Default Alt](https://img.youtube.com/vi/W5okUciwFkI/maxresdefault.jpg)](https://youtu.be/W5okUciwFkI)  
https://youtu.be/W5okUciwFkI


![Serial HC06 to Arduino](Image/xdtzdpyjebv08dykyn35k0tk0350pvkx.PNG)

## Step 2: Pair the device 
 Params > bluetooth > Pair device "HC-06"


## Step 3: Connect to it
### Blue
[Install Blue Term](https://play.google.com/store/apps/details?id=de.jentsch.blueterm&rdid=de.jentsch.blueterm) (Don't seem to work for me)   

### Sena
[![Sena BTerm](Image/ipf6edz4krhxp17zc9l94fh1r8fruk51.jpg)](https://youtu.be/DI6Oda6fsSY?t=317)  
https://youtu.be/DI6Oda6fsSY?t=317  
[Sena BTerm](https://play.google.com/store/apps/details?
id=com.sena.bterm)   

[PDF](http://homepages.ihug.com.au/~npyner/Arduino/GUIDE_2BT.pdf)

## Step x: Unity Package
- [Asset Documentation](https://techtweaking.github.io/docs/)
- [4 minutes toto](https://youtu.be/W5okUciwFkI)

### Arduino Test on PC Terminal
``` C
void setup () {
  Serial.begin(9600);
}

void loop() {
  if(Serial.available())
    Serial.print((char)Serial.read());
}
```

___________
Try by me 
## Replace Blue Terms
- [Ardino controller](https://play.google.com/store/apps/details?id=com.giumig.apps.bluetoothserialmonitor&rdid=com.giumig.apps.bluetoothserialmonitor)


## Italiano good tutorial
https://youtu.be/M7DTEcdzDTI


## App Inventer  vs Unity ?
https://youtu.be/jR4wX7GF9gQ?t=166

## Ryan Tips & Tricks
- [Bluetooth Electronics](https://play.google.com/store/apps/details?id=com.keuwl.arduinobluetooth&rdid=com.keuwl.arduinobluetooth)
Basicly it is a interface ui that allow to send letter in the terminal from image. Cool to prototype without coding. 
/!\ Still need to push a Arduino Script



## Ready good tutorial 
(Unwatch yet)
[![Default Alt](https://img.youtube.com/vi/7XdSGU_W4ho/maxresdefault.jpg)](https://youtu.be/7XdSGU_W4ho)  
https://youtu.be/7XdSGU_W4ho



-----------

### Set Name and baud rate
``` c
/*This sketch Configures the name and baud rate of an HC 06 Bluetooth module */
char message1[10];//need length of chars being read +1 for null character
char message2[9];

void setup() {
  // set baud rate then delay to give user time to open serial monitor
  Serial.begin(9600);
  delay(5000);
  //Send command to set name of HC06 module, with the below command name will change to "forcetronics"
  Serial.print("AT+NAMEForceT");
  delay(600); //HC06 requires 500 msec for reply
  int8_t count = 0; //declare and intialize count 
  while(1) { //loop until OKsetname is read and cleared from buffer
    if(Serial.available()) {
        message1[count] = Serial.read(); //read in char
        count++; 
        if(count == 9) break; //after we get all 9 char break out of loop
    }
    delay(10);
  }
  
  //Send AT command to change baud rate to 115200
  Serial.print("AT+BAUD8");
  delay(600); //HC06 requires 500 msec for reply
  count = 0; //intialize count
  while(1) { //loop until OK115200 is read and cleared from buffer
    if(Serial.available()) {
        message2[count] = Serial.read(); 
        count++; 
        if(count == 8) break; 
    }
    delay(10);
  }
  
  //print out each message to make sure it worked
  Serial.println("");
  Serial.println(message1);
  Serial.println(message2);
}

void loop() {
 //do nothing
  delay(50);
}
```