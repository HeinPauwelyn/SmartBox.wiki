There are two possible solutions to this problem. A first solution is at the chart below.

## Solution one


The smart bow has a GPS station with him and sends the GPS location to IoT hub. This is then read by a webjob which converts the data into the database. If the user requests the location via the application, there is via an API, the data read out from the database.

The application is made with Xamarin for Android, Windows and iOS. The web application is created with ASP.NET MVC and will only contain APIs. The Xamarin app ASP.NET app and webjob be programmed using the C # language. The Smartbox contains an Arduino with GPS receiver and a Raspberry Pi. The language used for this are Python and Arduino. The database will be an SQL database.

Below is a schematic.

[![][2]][2]

## Solution two

Same as a single solution without IoT Hub. Is if anything more difficult in terms of implementation.

[![][1]][1]

[1]: https://raw.githubusercontent.com/HeinPauwelyn/SmartBox/master/Schemas/Smartbox-01.png
[2]: https://raw.githubusercontent.com/HeinPauwelyn/SmartBox/master/Schemas/Smartbox-02.png