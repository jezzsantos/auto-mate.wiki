(This documentation is pre-release)

# Design Goals

_(What we learned from the NuPattern project)_

## Don't be deeply integrated in any IDE (Design nor runtime experience)

* Being tied to a specific IDE (such as Visual Studio Ultimate 2010, 2012, 2013) limited the developer audience considerably
* Integrating with a specific IDE (such as Visual Studio Ultimate 2010, 2012, 2013) made the design tools constrained to what VS could do, and/or the contributor's ability to customize VSX (very difficult, rare knowledge set, and out of reach for most developers in the world). Also, having to upgrade every VS version, when many of the extensibility points change between versions, and some are obsoleted even!

## Messaging

Customers need to understand from the start that what they are going to get is a toolkit that was derived from their code base. Not a general toolkit that someone else created for them. The code that will be created is code that they created. We have to distance ourselves from the idea that this is another code generator technology.