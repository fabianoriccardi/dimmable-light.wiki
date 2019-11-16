During the development, I have tested different boards, each one with its own peculiarities such as working voltage (3.3V/5V), activation current and zero-cross waveform. You should pay special care to the latter because it may introduce sneaky misbehavior in your system. In the following picture, you can see how much it can differ. 

![IMG_5906](https://user-images.githubusercontent.com/7937648/68342954-071f6000-00ec-11ea-8428-59e696127efd.JPG)
Legend: (X: 100us/div; Y: 1V/div)

These 2 zero-cross waveforms belong respectively to:

* [RobotDyn 1-channel dimmer](https://robotdyn.com/ac-light-dimmer-module-1-channel-3-3v-5v-logic-ac-50-60hz-220v-110v.html) (open source schematic)
* [Krida Electronics 8-channel dimmer board](http://www.inmojo.com/store/krida-electronics/item/8-channel-ac-light-dimmer-module-arduino/)

The main difference is that the first is analogic while the second is digital. An analogic signal may generate a train of interrupts, depending on the specific hardware, hence you should avoid this situation. You may "digitalize" this signal inserting a Schmitt trigger or you may enable *filter zero-cross interrupts* functionality embedded in this library. For more info look at [[Parameters]] page.

