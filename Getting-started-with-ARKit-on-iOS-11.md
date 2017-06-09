Apple’s new ARKit APIs make it possible to build compelling augmented reality apps that can run on iOS devices with A9 or A10 processors.

The potential to build the next Pokemon Go has many folk without much iOS/Unity development experience looking to get started — and while Apple’s new capabilities are truly impressive and the WWDC session on the APIs is very informative, the written documentation for ARKit is very sparse. 

To help others get to experimenting, this guide walks through installing the iOS 11 beta on your phone or tablet, building a basic ARKit demo, and setting up Unity to build more advanced apps and games.


# Registering a developer account

In order to run your experiments on an actual iPhone or iPad, you'll need to register with Apple's developer program. For $99 a year, you'll get access to the latest betas of MacOS, iOS, tvOS, watchOS, and Xcode in addition to the aforementioned ability to run apps you build on your own devices (rather than in a simulator, which doesn't let you do much with AR anyway).

To register, go the the [Apple developer site](https://developer.apple.com), click on the Account button on the top right of the page, and sign in with your Apple ID. If you're not already registered, you should be presented with the option to create an account.

# Get the Xcode 9 beta

Now that you've got a developer account, it's time to get the Xcode 9 beta and iOS 11 SDKs that will let you build ARKit apps.

[Follow this link](https://developer.apple.com/develop/) to the "Develop" section of Apple's developer site, then click on "Downloads":

![](http://i.imgur.com/MkJ9I9m.jpg)

From there, click download on the latest Xcode 9 beta:

![](http://i.imgur.com/B2EU4hb.jpg)

This will download a compressed archive called "Xcode_9_beta.xip" to your Downloads folder.

Double click on the archive, and click through the various agreements/prompts. An icon named "Xcode-beta" will appear in your Downloads folder — to keep things organized you can drag that over to the Applications folder in the sidebar to the left in Finder.

# Put iOS 11 on an iPhone/iPad

For this step, we'll need the device you're going to run your ARKit experiments on. It needs to have an A9 or A10 chip — so that means iPhone 6s or 6s Plus, the iPhone 7 or 7 Plus, the new $329 9.7-inch iPad, or any iPad Pro.

A warning, however — beta operating systems aren't intended for broad use for a reason. They can be buggy, have inexplicable performance issues, cause apps to crash or features to no longer work. Example: Last year I couldn't use the AR feature in Pokemon Go right while it was the hot fad because the iOS 10 beta broke its access to the gyroscope in my phone. It's best to put the beta for iOS 11 on a device that isn't your daily driver.

On your iPhone or iPad, you're going to again [follow this link](https://developer.apple.com/develop/) to the "Develop" section of Apple's site. Again, tap on the "Downloads" section, log in, and tap download on the iOS 11 beta:

![](http://i.imgur.com/VfSPwDN.png)