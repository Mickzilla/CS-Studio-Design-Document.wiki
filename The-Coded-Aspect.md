What I desired to progress with in terms of coding in relation to the project was the ability to get Google Maps to work and be incorporated. Thus the apk which can be accessed [Here](https://github.com/Mickzilla/CS-Studio-Design-Document/blob/master/app-debug.apk) and the code in a zip folder can be accessed [Here](https://github.com/Mickzilla/CS-Studio-Design-Document/blob/master/CardographyMapFrame.zip)

I used Android Studio to create the Google Maps interaction. The main code was written in Java with a XML sheet as well.
The first thing I needed to do was get access to the Google Maps API (  `android:value="API Key"/> `)and thus I linked credentials I got for accessing Google Maps to the code in the XML file. The XML file was also filled with user permissions so that the app could get the location of the user through their phones internet, however as I will mention in bugs I was unable to get the location tracking to work. 

The meat of the code was located in the Java file. Located at the top was where I would need to import any assets or classes for the code to work. In the main section under the protected and public void section of the code is where I would get the programme display Google Maps via someones phone. While I am not the best at code,I was happy that I was able to get a version of Google Maps running on my phone working completely separate from the official app from the play store. However as I while mention in the Bugs there was a weird issue.

In Conclusion the interaction I have coded is the ability to code up and use Google Maps with the goal that I could incorporate it into the rest of the application.

### Bugs

I encountered two main bugs with my code. The first which when I looked it was an issue in general when using Google Maps via Android Studio. Is that the app wont run on an emulator and for me crashed whenever I tried it via the emulator's in Android Studio. Thankfully I was able to run the interaction on my phone by turning on developer options. Therefore you need to run the apk on a phone to see the map working.

The main issue I got was trying to get the map to track where you were, the function `mMap.setMyLocationEnabled(true); ` was meant to be what I would use enable the user of location tracking but it did not work in the end.
The error code was from buildGoogleApiClient which I tried to use but caused the error and then I cut the code due to it. This code can be found below and would be inserted after the `mMap.setMyLocationEnabled(true); ` and is reasonable for all @Overrides at the bottom of my code.

`protected synchronized void buildGoogleApiClient()`

`{`

  `client = new GoogleApiClient.Builder(this)`

  `.addConnectionCallbacks(this)`

  `.addOnConnectionFailedListener(this)`

  `.addApi(LocationServices.API)`

  `.build();`

`}`

it was the `.addApi(LocationServices.API)` that was causing the error and I was unable to import either LocationServices or API as a class to try and resolve the issue.