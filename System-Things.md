# WinMQTTHub.SystemThings Library

WinMQTTHub comes with predefined things targetting System functionallity. Does not requires any user interactive environment. Can be used with WinMQTTHub.App or WinHQTTHub.service applications.

#### Shutdown

<table><tr>
  <th>Topic:</th><td> /winmqtthub/system/commands/shutdown </td>
</tr><tr>
  <th>Payload:</th><td>-</td>
</tr><tr><td colspan="2">
  initiates a system shutdown
</td></tr></table>

#### Reboot

<table><tr>
  <th>Topic:</th><td> /winmqtthub/system/commands/reboot </td>
</tr><tr>
  <th>Payload:</th><td>-</td>
</tr><tr><td colspan="2">
  initiates a system reboot
</td></tr></table>

#### Run

<table><tr>
  <th>Topic:</th><td> /winmqtthub/system/commands/run </td>
</tr><tr>
  <th>Payload:</th><td>Command:string, Argument:string, WorkingDirectory:string</td>
</tr><tr><td colspan="2">
  Runs given command, non-interactive
</td></tr></table>