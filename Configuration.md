Hub application uses following parameters;

<table>
<tr><th>Property</th><th>Description</th><th>Default</th></tr>
<tr><td> BrokerUrl</td><td> URL of the MQTT broker to use. </td><td> tcp://localhost:1883 </td></tr>
<tr><td> BrokerUsername </td><td> Username used when connecting to MQTT broker. </td><td> </td></tr>
<tr><td> BrokerPassword </td><td> Password used when connecting to MQTT broker. </td><td> </td></tr>
<tr><td> ClientId</td><td> Client ID to present to the broker. </td><td> WinMQTTHub </td></tr>
<tr><td> TopicPrefix</td><td> Client ID to present to the broker. </td><td> winmqtthub </td></tr>
<tr><td> ReconnectInterval </td><td> Time interval between connection attempts in seconds. </td><td> 5 </td></tr>
<tr><td> ModuleAssemblyPattern </td><td> Assembly search pattern for addon things. </td><td> *.*Things.dll </td></tr>
</table>