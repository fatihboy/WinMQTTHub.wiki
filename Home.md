# WinMQTTHub 

Enterprisecoding WinMQTTHub is an application/service/library which allows you to remotely control your Windows system over MQTT.

WinMQTT consist of tree main components;
<table>
<tr><th>Component</th><th>Description</th></tr>
<tr><td>WinMQTTHub.Core</td><td>Main library for WinMQTTHub.  Entry class ** Hub ** located within this assembly.</td></tr>
<tr><td>WinMQTTHub.App</td><td>WinMQTTHub desktop application. Acts as a simple desktop application wrapper for ** Hub ** class.</td></tr>
<tr><td>WinMQTTHub.Service</td><td>WinMQTTHub service application. Acts as a simple windows service wrapper for ** Hub ** class.</td></tr>
</table>

All WinMQTT functionality provided by addon libraries. WinMQTT comes with following predefined libraries;
* [Desktop Things](https://github.com/fatihboy/WinMQTTHub/wiki/Desktop-Things)
* [System Things](https://github.com/fatihboy/WinMQTTHub/wiki/System-Things)