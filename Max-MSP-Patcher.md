# **Logic Pro X**

**Please note: The click tracks in the video examples are loud, please turn the volume.**

The image below shows the Logic Pro X tab for the Max MSP Patch.

![screen shot 2018-05-14 at 21 48 02](https://user-images.githubusercontent.com/37668168/40022657-8db15fc8-57c0-11e8-81d1-907e743363fc.png)

In order for the Behringer BCF-2000 to connect with Max, they both needed to communicate with one another. This was achieved by using creating a new select object ![screen shot 2018-05-15 at 21 30 10](https://user-images.githubusercontent.com/37668168/40081903-4a627762-5887-11e8-9b74-1502788a9adb.png) which was connected to the midi controller number that represented a button on the BCF-2000.

The select object was then linked to a bang object followed by another bang connected to a message box. The message box contains a push command ![screen shot 2018-05-15 at 23 11 47](https://user-images.githubusercontent.com/37668168/40086227-67dfe19a-5895-11e8-9fd3-d4b073f0ff19.png) followed by the midi message that is sent to Logic Pro X allowing Max to control the 'play' function among others. 

The midi messages used to control Logic were gathered used OSCulator. ![screen shot 2018-05-15 at 23 29 36](https://user-images.githubusercontent.com/37668168/40086833-ef0ba1fc-5897-11e8-99a0-dd11b97d32ef.png)

The video link below shows, a more detailed look at the Logic Pro X tab of the Max MSP Patch and the steps taken to create it.

https://drive.google.com/file/d/1orRdBh9i7fRXTmNUGhb-PeVxFruPvK2a/view?usp=sharing

# **Pro Tools**

The image below shows a screenshot of the Pro Tools tab for the Max MSP Patch.

![screen shot 2018-05-19 at 12 36 44](https://user-images.githubusercontent.com/37668168/40268211-5329c74c-5b61-11e8-9043-24f3277a326f.png)

The video link below shows, a more detailed look at the Pro Tools 12 tab of the Max MSP Patch and the steps taken to create it.

https://drive.google.com/file/d/1hAopHyeaUuIZNpiy2x9uMxO9lvhf69lm/view?usp=sharing

Pro Tools was connect to Max MSP using the same steps taken in the Logic example, shown above. However, when it came to getting the controller to respond with Pro Tools there were different steps that needed to be taken. In Pro Tools the via the peripherals section. A new  controller had to be created and the input and outputs changed to the reflect this. 

![screen shot 2018-05-19 at 13 06 29](https://user-images.githubusercontent.com/37668168/40268469-8916b7c6-5b65-11e8-8749-6975450f95f4.png)

It is important to make the midiin a object is connected to the Behringer BCF-2000. This is can be by done by selecting it via the object-specific option. This will allow the controller to connect with Logic Pro X as well as Pro Tools 12 as shown in the image below.

![screen shot 2018-05-19 at 12 33 09](https://user-images.githubusercontent.com/37668168/40268188-0d332274-5b61-11e8-96b7-173d8e74287b.png)


