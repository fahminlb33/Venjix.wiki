In this example you can see how to send data from NodeMCU to Venjix.
We will be using DHT22 sensor and then sending the data to Venjix
every 5 seconds. The tutorial will be split into two parts, setting
up Venjix sensors and writing code for the NodeMCU.

## Setup Venjix Sensors Field

I expect you to already have a working Venjix server running in your
local network. Login to Venjix system and add three sensors with
these configuration:

Sensor Name | Display Name
------------|-------------
temp        | Temperature
rhi         | Relative Humidity
tempidx     | Heat Index

Above configuration will be used to define our sensor data and used
in Venjix API in the microcontroller code below.

If you don't have an already running Venjix server, then see
[Deployment](https://github.com/fahminlb33/Venjix/wiki/Deployment)
page to learn more.

## Setup NodeMCU

For the NodeMCU part, you'll need Arduino IDE with extra libraries
and board to program the microcontroller. I suggess reading below
repositories for more information.

1. ESP8266 Board (https://github.com/esp8266/Arduino)
2. DHT sensor library (https://github.com/adafruit/DHT-sensor-library)

Install both board and library and you're good to go. Create a new
Arduino project (I'll use Arduino IDE and Visual Studio Code + extension),
then copy these code:

```cpp
#include <ESP8266WiFi.h>
#include <ESP8266HTTPClient.h>
#include <WiFiClient.h>
#include <DHT.h>

#define DHTPIN D2
#define DHTTYPE DHT22

const char *ssid = "SSID-HERE";
const char *password = "PASSWORD-HERE";

unsigned long lastTime = 0;
unsigned long timerDelay = 5 * 1000; // 5 seconds

String serverName = "HOSTNAME-HERE/api/data?key=KEY-HERE";

DHT dht(DHTPIN, DHTTYPE);

void setup()
{
    Serial.begin(9600);

    dht.begin();
    WiFi.begin(ssid, password);

    Serial.println(F("Connecting to Wi-Fi"));
    while (WiFi.status() != WL_CONNECTED)
    {
        delay(500);
        Serial.print(".");
    }

    Serial.print(F("Connected to WiFi network with IP Address: "));
    Serial.println(WiFi.localIP());
}

void loop()
{
    // wait berfore reading
    if ((millis() - lastTime) < timerDelay)
    {
        return;
    }

    float h = dht.readHumidity();
    float t = dht.readTemperature();

    if (isnan(h) || isnan(t))
    {
        Serial.println(F("Failed to read from DHT sensor!"));
        return;
    }

    float hic = dht.computeHeatIndex(t, h, false);

    Serial.print(F("Humidity: "));
    Serial.print(h);
    Serial.print(F("%  Temperature: "));
    Serial.print(t);
    Serial.print(F("*C Heat index: "));
    Serial.print(hic);
    Serial.println(F("*C "));

    if (WiFi.status() != WL_CONNECTED)
    {
        lastTime = millis();
        return;
    }

    // Build request URL
    String serverPath = serverName + "&temp=" + String(t) + "&rhi=" + String(h) + "&tempidx=" + String(hic);

    HTTPClient http;
    http.begin(serverPath.c_str());

    int httpResponseCode = http.GET();
    if (httpResponseCode > 0)
    {
        Serial.print("HTTP Response code: ");
        Serial.println(httpResponseCode);
        
        String payload = http.getString();
        Serial.println(payload);
    }
    else
    {
        Serial.print("Error code: ");
        Serial.println(httpResponseCode);
    }

    // Free resources
    http.end();
    lastTime = millis();
}
```

In above code, you'll notice several placeholder value such as:

 Variable | Placeholder | Description | Example
----------|-------------|-------------|--------
`ssid`    | SSID-HERE   | Your Wi-Fi access point name | MyHomeWifi
`password` | PASSWORD-HERE | Your Wi-Fi access point password | password123
`timerDelay` | 5 \* 1000 | Delay between sensor reading and sending data to Venjix (in miliseconds) | 5 \* 1000
`serverName` | HOSTNAME-HERE & KEY-HERE | Venjix host name and API key | http://localhost:5000/api/data?key=mykey

Also, for the DHT sensor, you need to change two prepeocessor directive:

 #define  | Default Value | Description | Example
----------|---------------|-------------|--------
`DHTPIN`  | D2            | DHT22 signal pin, see your board for pin number | D2
`DHTTYPE` | DHT22         | DHT sensor type  | DHT22

You'll need to change those values according to your Venjix server
configuration. Otherwise, the data will not get sent to Venjix.
Upload the code after you finish editing them. As soon as your
microcontroller reboots, it should send new data to Venjix and displays
current sensor reading on serial monitor window.

### Using Ngrok

If you don't have port forwarding or you have a firewall in your PC,
you can use Ngrok to forward your local port. First go to Ngrok website
and register for a new account. Then download the Ngrok binary and
open up a new terminal window, then execute:

```shell
ngrok http 5000
```

You can specify different port if you have Venjix running in another port.
After that you'll have a unique Ngrok address, use that address as your
hostname in above microcontroller configuration.

## Screenshots

Venjix running in a local server and forwarded using Ngrok.

![](images/nodemcu-example1.png)