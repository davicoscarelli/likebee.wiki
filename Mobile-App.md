<p align="center">
  <img src="https://user-images.githubusercontent.com/48040161/89069876-642e0680-d34a-11ea-9528-1d3182e29c2f.png">
</p>

# Mobile App

The mobile app is where the user (person who discard their garbage in the HiveBin to obtain LikeBee Points) get the points and use them in exchange for discounts in partner stores.
It was build in React Native and has 3 main parts.
We didn't upload the code of it because of the size. Instead, we uploaded the APK if you want to test it. Also, we are linking an online mockup of the app if you don't want to install it on your device.

Contents:
 * [Home](https://github.com/davicoscarelli/likebee/wiki/Mobile-App#home)
 * [Code Scanner](https://github.com/davicoscarelli/likebee/wiki/Mobile-App#code-scanner)
 * [Marketplace](https://github.com/davicoscarelli/likebee/wiki/Mobile-App#marketplace)
 * [Online Demo](https://github.com/davicoscarelli/likebee/wiki/Mobile-App#online-demo)

## Home
The home page is where the users are aware of how much points they have. It is a clean interface written in Dart and the back-end written in Javascript. The back-end is responsible for making a CRUD from the database of the user's points and saving it on an `AsyncStorage`.

This is how it looks:
<p align="center">
  <img height="500" src="https://user-images.githubusercontent.com/48040161/89088935-39a37400-d371-11ea-869e-554f7194920f.jpeg">
</p>

## Code Scanner
This page is where the users scans the QRCodes to obtain the points. Its interface is written in Dart and the back-end written in Javascript. The back-end is responsible for two key functionalities: Save the points obtained by the user, and Log the information of the garbage in the database (Such as location, time, type, and amount of material).

This is how it looks:
<p align="center">
  <img height="500" src="https://user-images.githubusercontent.com/48040161/89089145-483e5b00-d372-11ea-80dd-cfbffafee99c.jpeg">
  <img height="500" src="https://user-images.githubusercontent.com/48040161/89089194-7b80ea00-d372-11ea-81c1-d2635882fcbe.jpeg">
</p>

## Marketplace
The Marketplace is where the users can exchange their LikeBee Points for discounts for partner stores. Its interface is written in Dart and the back-end written in Javascript. The back-end is responsible for making a CRUD of all products available close to the user, as well as all the logic behind the generation of the discount codes.

This is how it looks:
<p align="center">
  <img height="500" src="https://user-images.githubusercontent.com/48040161/89089457-b6375200-d373-11ea-9d46-88138333d3e4.jpeg">
  <img height="500" src="https://user-images.githubusercontent.com/48040161/89089460-c3ecd780-d373-11ea-9eb9-ad63b57d9e39.jpeg">
</p>

## Online Demo
Click on the image below to test the app online!

<a href="https://appetize.io/app/qzfuqckk74p7eef032hqb1dvp0?device=pixel4xl&scale=75&orientation=portrait&osVersion=8.1&deviceColor=black" >
 <p align="center">
   <img height="500" src="https://user-images.githubusercontent.com/48040161/89088935-39a37400-d371-11ea-869e-554f7194920f.jpeg">
 </p>
</a>