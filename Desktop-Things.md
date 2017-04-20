# WinMQTTHub.DesktopThings Library

WinMQTTHub comes with predefined things targetting desktop functionallity. Requires user interactive environment. Can be used with WinMQTTHub.App desktop application.

#### Open

<table><tr>
  <th>Topic:</th><td> /winmqtthub/desktop/commands/open </td>
</tr><tr>
  <th>Payload:</th><td>URI:string</td>
</tr><tr><td colspan="2">
  Opens given URL
</td></tr></table>

#### Run

<table><tr>
  <th>Topic:</th><td> /winmqtthub/desktop/commands/run </td>
</tr><tr>
  <th>Payload:</th><td>Command:string, Argument:string, WorkingDirectory:string</td>
</tr><tr><td colspan="2">
  Runs given command, interactive
</td></tr></table>

#### SendKey

<table><tr>
  <th>Topic:</th><td> /winmqtthub/desktop/commands/sendkey </td>
</tr><tr>
  <th>Payload:</th><td>Key:string</td>
</tr><tr><td colspan="2">
  Sends given key
</td></tr></table>