# WinMQTTHub 

Enterprisecoding WinMQTTHub is an application/service/library which allows you to remotely control your Windows system over MQTT.

WinMQTT consist of tree main components;
<table>
<tr><th>Component</th><th>Description</th></tr>
<tr><td>WinMQTTHub.Core</td><td>Main library for WinMQTTHub.  Entry class ** Hub ** located within this assembly.</td></tr>
<tr><td>WinMQTTHub.App</td><td>WinMQTTHub desktop application. Acts as a simple desktop application wrapper for ** Hub ** class.</td></tr>
<tr><td>WinMQTTHub.Service</td><td>WinMQTTHub service application. Acts as a simple windows service wrapper for ** Hub ** class.</td></tr>
</table>

Sends following message with json payload during start up and shutdown phases;

#### System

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
All WinMQTT functionality provided by addon libraries. WinMQTT comes with following predefined libraries;
* [Desktop Things](https://github.com/fatihboy/WinMQTTHub/wiki/Desktop-Things)
* [System Things](https://github.com/fatihboy/WinMQTTHub/wiki/System-Things)