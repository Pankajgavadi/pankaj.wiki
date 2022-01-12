Introduction

The initial motivation of this project comes from the daily issue that encountered by many international students during their grocery shopping. There are many different kinds of coin used in the US.: quarter dollar, dime, 5 cents, 1 cent, and international students often have a hard time when they are trying to use some of the change they got after grocery shopping. They can barely distinguish between 5 cent, 1 cent and 1 dim without taking a really close look at them. Thus, for this project, we propose a device that can do the job for us.

For this project, we were interested in using computer vision based technology along with image processing to design a sorting machine that can sort some common US coins automatically for us. The design was built on the Raspberry Pi platform with OpenCV. Thie device utilizes several image processing techniques to perform the coin classification. This device support speed control at users’ will, and provides general information, such as coin type, counts, and total value of a single round of operation instead of simply doing the sorting. By using this device, user can not only have a bunch of coins sorted in order, but also obtain a total value of the change been sorted.

![](https://courses.ece.cornell.edu/ece5990/ECE5725_Spring2018_Projects/sl2954_gc535/website/sample_cool_website/pics/project.jpg)

Project Objective:
* The machine will be able to distinguish between one cents, 5 cents, dime, and quarter coins.
* The machine will be able to collect the sorted coins with a relatively high accuracy.
* The machine will keep track of the total value and the count of each kind after every operation.
* The device should support running speed control at any time at user’s will.
* The result of the detection (coin image) will be updated on the touch screen for users’ information.