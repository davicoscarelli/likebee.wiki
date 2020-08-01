<p align="center">
  <img src="https://user-images.githubusercontent.com/48040161/89069876-642e0680-d34a-11ea-9528-1d3182e29c2f.png">
</p>

# Like Bee

Caring Together, Because Everyone Counts – Using AL and IoT to increase recycling rates and unite people upon this cause. Watch on youtube our video pitch:

<a href="https://www.youtube.com/watch?v=T_n7cvsEm_Q">
  <p align="center">
    <img width="600" src="https://user-images.githubusercontent.com/48040161/89090654-aec77700-d37a-11ea-9a5b-916cf453d604.png">
  </p>
</a>

***

## How it works:
Advanced yet simple. Like Bee basic functionalities work based on our intelligent waste bins, the HiveBins, which are installed at public spaces, shopping centers, restaurants and etc. Those trash bins are constantly locked and in order to use them, one must first connect with it through a QR code. After connecting, the HiveBin will keep its door unlocked for 12 seconds. The waste must be disposed one item per time, and each time something is added, one picture of the inside of the HiveBin is taken. After the 12 seconds, all the pictures are analyzed by a convolutional neural network (run into the device) which identifies what kind of waste was disposed on it, and the resulting amount of Like Bee points is sent to the user account according to what was disposed (e.g.: 15 points for a 2L pet bottle, 10 points for a 1L one, and 1 point for a straw). Besides that, if any non-recyclable waste is deposed (e.g.: organic garbage) the user connected with the HiveBin receives one strike. 
In the end of each day all HiveBins around a city send statics regarding what was disposed on each device (e.g.: the number of each different type of recyclable waste) to a specific database. These data may be used by the local government to focus its awareness campaigns regarding the environment in the neediest areas. All this data transition is done thought our IoT system, which we plan on basing in LoRaWAN technology—but we may use mobile data in sim chips at first, while there are just a few HiveBins in use.

<p align="center">
  <img src="https://user-images.githubusercontent.com/48040161/89064963-49a35f80-d341-11ea-8cc7-09bd585444d2.png">
</p>

***
## Core Technologies:
#### General System:

* IBM Cloud Services (Database + Server)
* Convolutional Neural Network (Tensorflow)
* Mobile Application (React Native)

#### HiveBin's Hardware:

* Servo motors;
* Camera module (using Multilaser Nightvision WC045);
* Solenoid lock;
* Raspberry Pi 3;
* 7" touch display (10cm x 10 cm);
* Sim chip or LoRaWan System;


***


## Our Path so Far:


As of now, LikeBee was already internationally recognized, being one of the 12 ImagineCup 2020 American finalists – being the only South American team among those. Besides that, on April 14th our team made a presentation during the inaugural event of the FB Ideias, an entrepreneurship focused space in our city. During this event, some people demonstrated explicit interested in our startup, including the CEO of our city biggest shopping center franchise, Iguatemi, which has 14 shopping centers and 3 commercial towers all over Brazil. Our negotiations were postponed due to the COVID outbreak.
Moreover, LikeBee had an ongoing pilot project to be conducted with the partnership of Farias Brito school system, in which we planned to test out the startups sustainability, getting a better accuracy regarding how much of each discount we must keep to our company, besides measuring the students response to our incentives towards recycling. Again, we had to postpone our plans due to the quarantine.


***

## Our Team:
* [Davi Coscarelli](https://www.linkedin.com/in/davicoscarelli/) (Tech guru)
* [Ícaro Bacelar](https://www.linkedin.com/in/%C3%ADcaro-bacelar-0b8530171/) (Business man)

<p align="center">
  <img src="https://user-images.githubusercontent.com/48040161/89066719-4f4e7480-d344-11ea-9a90-5bd069a9cbf1.jpg">
</p>
