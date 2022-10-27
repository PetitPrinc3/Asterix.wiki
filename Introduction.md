# Introduction


>&nbsp;&nbsp;&nbsp;&nbsp;This research project is about protecting production networks from a malware infection induced by the use of USB media to transfer potentially malicious files.  


&nbsp;&nbsp;&nbsp;&nbsp;Over the recent years, the cybersecurity threats faced by companies have surged. While people are getting more and more educated regarding the use of USB media and the handling of documents from unknown sources, these infection vectors remain actively exploited by attackers. This is so commonly used because of the wide threat surface proposed by USB devices. From flaws in the USB firmware design to simple corrupted documents on an unknown USB key, the possibilities are endless. The USB protocol is insecure by design and is only being addressed since the arrival of USB type C connectors, just about twenty years after its appearance.  
To protect themselves from this kind of menace, institutions equip themselves with USB malware cleaner kiosks. There is a variety of existing stations that come in all kinds of shapes and with all kinds of functionalities. The idea behind these devices is to plug in the insecure USB drive and have it analyzed through the machine before eventually somehow transferring files to the production network. However, it seems that most of the time, the solutions adopted are not optimal be it in the service they offer, their price or dimensions.  

&nbsp;&nbsp;&nbsp;&nbsp;With that in mind, we wondered why some institutions would settle for complete regular systems which take space, cost money and often provide a very basic solution. We wondered to what extent it would be possible and profitable to build a completely Open-Source, small factor and efficient kiosk.  

&nbsp;&nbsp;&nbsp;&nbsp;In this report, we will first present the choices we made regarding the design of our device. We will present the chosen hardware as well as the system’s architecture. We will then explain how we built the device, digging deeper in the software we developed as well as in the safety precautions that we took. Finally, we will explain the limitations of the device, the remaining issues and our long term hopes regarding this project.  
