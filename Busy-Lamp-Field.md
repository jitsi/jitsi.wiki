# Description
The Busy Lamp Field plugin allows to add a set of SIP extensions to the contact list. Each extension is listed as a contact item and monitors the state of an extension (offline, online, ringing, busy). In the ringing state, a call can be picked up.

# Configuration
This plugin is disabled by default and can only be configured with [[provisioning|Provisioning]] or by manually editing an account's properties.

## General configuration
| Property | Type | Default | Description |
|:-------- |:-----|:--------|:------------|
|net.java.sip.communicator.plugin.busylampfield.ENABLED|boolean|false|Enables the UI part of the plugin|

## Per SIP account configuration
| Property | Type | Default | Description |
|:-------- |:-----|:--------|:------------|
|net.java.sip.communicator.impl.protocol.sip.`<ACCOUNT_ID>`.BLF_ENABLED|boolean|false|Enables the protocol provider part of the plugin|
|net.java.sip.communicator.impl.protocol.sip.`<ACCOUNT_ID>`.BLF_LINE.`n`.Name|string|-|Name of the monitored line in the contact list|
|net.java.sip.communicator.impl.protocol.sip.`<ACCOUNT_ID>`.BLF_LINE.`n`.Group|string|-|Name of the group in the contact list|
|net.java.sip.communicator.impl.protocol.sip.`<ACCOUNT_ID>`.BLF_LINE.`n`.Address|string|Monitored Lines|The extension address to monitor|
|net.java.sip.communicator.impl.protocol.sip.`<ACCOUNT_ID>`.BLF_LINE.`n`.Pickup|string|-|Dial-template Asterisk servers|

The `BLF_LINE` account properties can be repeated any number of times. The properties of a monitored extension (or line) are grouped with the `n` part. `n` can be any string, but cannot contain `. =` (dot, blank, equals) characters.

# Asterisk specifics
Asterisk does not correctly implement [RFC 4235](https://tools.ietf.org/html/rfc4235). As a workaround, you can specify the `Pickup` line property. `\1` in the template is replaced with the monitored extension. For FreePBX, specify `**\1`.