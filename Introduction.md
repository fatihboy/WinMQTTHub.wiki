# WinMQTTHub 

Enterprisecoding WinMQTTHub is an application/windows service/library which allows you to remotely control your Windows system over MQTT.

WinMQTT consist of tree main components;
<table>
<tr><th>Component</th><th>Description</th></tr>
<tr><td>WinMQTTHub.Core</td><td>Main library for WinMQTTHub.  Entry class ** Hub ** located within this assembly.</td></tr>
<tr><td>WinMQTTHub.App</td><td>WinMQTTHub desktop application. Acts as a simple desktop application wrapper for ** Hub ** class.</td></tr>
<tr><td>WinMQTTHub.Service</td><td>WinMQTTHub service application. Acts as a simple windows service wrapper for ** Hub ** class.</td></tr>
</table>


### System status

**Hub** class Sends following message with **JSON** payload during start up and shutdown phases;

<table><tr>
  <th>Topic:</th><td> /winmqtthub/system/online </td>
  <th>QoS:</th><td> 2 </td>
  <th>Persistent:</th><td> yes </td>
</tr><tr>
  <th>Payload:</th><td colspan="5"> state:boolean </td>
</tr><tr><td colspan="6">
  True when WinMQTTHub is running, false otherwise.
</td></tr></table>

### Addons

All WinMQTTHub functionality provided through addon libraries. WinMQTT comes with following predefined libraries;
* [Desktop Things](https://github.com/fatihboy/WinMQTTHub/wiki/Desktop-Things)
* [System Things](https://github.com/fatihboy/WinMQTTHub/wiki/System-Things)

### Extensibility

WinMQTTHub has build in addon support. Details on extensibility can be found on [wiki page](https://github.com/fatihboy/WinMQTTHub/wiki/Extensibility). Please feel free to contribute with your own addons.
