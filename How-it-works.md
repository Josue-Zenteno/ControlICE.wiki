<html>
   <head>
   </head>
 
   <body>
     <div>
      <img src="https://media.discordapp.net/attachments/813809790765367307/829302158066712656/unknown.png" width="90" height="90" align = "left">
      </img>
     </div>
   </body>
 </html>
 
# How does ControlICE work?
First things first, **ControlICE** is an electricity consumption monitoring system that, for the moment, only works with [Wibeee](https://wibeee.com/wibeee-home/) devices. For this example, ControlICE is working with a pair of wibeee devices installed at ITSI Laboratory (UCLM).

## ControlICE project structure
| Component | Purpose |
| :--- | :--- |
| [ControlICE.py](https://github.com/Josue-Zenteno/ControlICE/blob/main/src/ControlICE.py) | Principal component that runs the program|
| [manager.py](https://github.com/Josue-Zenteno/ControlICE/blob/main/src/Components/manager.py) | Component that controls the **Work Flow** of the program |
| [rest_manager.py](https://github.com/Josue-Zenteno/ControlICE/blob/main/src/Components/rest_manager.py) | Component that makes a GET request to a given URL|
| [xml_manager.py](https://github.com/Josue-Zenteno/ControlICE/blob/main/src/Components/xml_manager.py) | Component that turns a given XML file into a Dictionary |
| [parser.py](https://github.com/Josue-Zenteno/ControlICE/blob/main/src/Components/parser.py) | Component that cleans the received data |
| [formatter.py](https://github.com/Josue-Zenteno/ControlICE/blob/main/src/Components/formatter.py) | Component that translates the date into the **Influx** supported format |
| [dispatcher.py](https://github.com/Josue-Zenteno/ControlICE/blob/main/src/Components/dispatcher.py) | Component that publishes the list of formatted messages into the MQTT topic "Consumo" |
| [manifest_manager.py](https://github.com/Josue-Zenteno/ControlICE/blob/main/src/Components/manifest_manager.py) | Auxiliary component that returns a determined value from the manifest.json |

## ControlICE Work Flow
ControlICE works like a swiss watch, every component has a purpose and it is a very specific one.

1) First, the [rest_manager.py](https://github.com/Josue-Zenteno/ControlICE/blob/main/src/Components/rest_manager.py) makes a GET request to the local server of one of the Wibeee devices that is installed at ITSI Lab. As a result of the request, an XML file with all the measurement values collected by the Wibeee device is returned.

2) Then it's time for the [xml_manager.py](https://github.com/Josue-Zenteno/ControlICE/blob/main/src/Components/xml_manager.py), that will turn the given XML file into a Dictionary. This is to work easily with the given data.

3) Once we have a Dictionary with the RAW data, it is time to clean it, this is done by the [parser.py](https://github.com/Josue-Zenteno/ControlICE/blob/main/src/Components/parser.py) component. Specifically all the unnecessary data is removed (device information and partial measurement values). This component returns a Dictionary with Key-Value pairs being every measurement type a key with it's related value.

4) Therefore the [formatter.py](https://github.com/Josue-Zenteno/ControlICE/blob/main/src/Components/formatter.py) component generates a list with all these data translated into the Influx supported format.

5) Finally once we have a list with all the formatted messages the [dispatcher.py](https://github.com/Josue-Zenteno/ControlICE/blob/main/src/Components/dispatcher.py) component starts publishing all the messages in the list into an MQTT topic.

6) Now it is time for **Telegraf** which reads from the topic and sends this data to the **InfluxDB** Cloud Server.

7) Finally **Grafana** plots the read values from influx.

This process is repeated every 10s.

## Picture of the complete Work Flow

