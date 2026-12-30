---
layout: post
title: homelab dial-up server with an innomedia ata
description: a dell d630 dials 555, asterisk routes the call, and a software modem answers
---

this setup lets an old laptop dial into a homelab over its built-in modem, log in over ppp, and load a web page. there is no phone line. an analog telephone adapter (ata) provides the phone jack, and asterisk routes the calls.

```
dell d630 modem
      |  phone cord
innomedia mta6328-2re, phone 1 (extension 101)
      |  ethernet (sip + rtp)
asterisk in docker
      |
software modem (extension 555) -> pppd -> demo web page
```

## hardware and addresses

- innomedia mta6328-2re, a 2-port ata, firmware V4.2.51 (may 2007)
- dell latitude d630 with its built-in modem
- linux docker host with two network connections: the ata's lan port and the normal network

**never connect the ata's phone jacks to a live phone line or house wiring.** the ata generates its own ringing voltage. don't touch the jacks while it's powered.

| what | address |
|---|---|
| ata, lan side | 192.168.99.1 |
| ata, wan side | 10.0.6.108 |
| docker host, ata lan | 192.168.99.198 |
| docker host, normal network | 10.0.2.163 |

## configure the ata

leave the wan port unplugged until provisioning is off. connect a computer to the lan port, browse to `http://192.168.99.1`, and log in. mine used the generic login, `Admin` / `password`. a carrier's firmware may use a different one.

### turn off carrier provisioning

these units were sold through voip carriers and can download settings from the carrier's server.

1. in **IP Network > Provisioning Setting**, uncheck **Enable Provisioning**. if you changed it, click **Save & Reboot**.
2. in **IP Network > DMS Setting**, uncheck **Enabled DMS**.

![provisioning page](/images/dialup/ata-provisioning.png)

### find the docker host's address

**IP Network > DHCP Server** lists it under **DHCP Leasing Information**. the lease can change, so set a static address on the host for a permanent setup. the **X** next to a lease deletes it.

![dhcp server page](/images/dialup/ata-dhcp.png)

### set the sip proxy and codec

in **VoIP > Profile Config**, set these fields and click **Save**:

| field | value |
|---|---|
| SIP Proxy | `192.168.99.198` |
| SIP Domain | `192.168.99.198` |
| Preferred Codec, first | `PCMU/8000` |
| Preferred Codec, other five | `-NONE-` |

PCMU (g.711 u-law) is uncompressed. speech codecs such as g.729 and g.723 distort a modem signal.

![profile config page](/images/dialup/ata-profile-config.png)

### set up the phone ports

in **VoIP > Port Config**, set these fields on the **Port 1** tab and click **Save**. repeat on **Port 2** with `102` and its password.

| field | value |
|---|---|
| User ID | `101` |
| Auth ID | `101` |
| Password | the password for 101 in asterisk |
| Call Waiting | unchecked |

call waiting is on by default, and its beep can drop a modem call.

![port config page](/images/dialup/ata-port-config.png)

### connect wan and check registration

plug in the wan port. my ata sent no sip packets until wan had a link, even though asterisk was on the lan side.

**Information > Port Status** should show both ports as **Registered**. this is mine during a dial-up call:

![port status page during a call](/images/dialup/ata-port-status.png)

### change the admin password

set a new one in **Management > Administrator**. the login page answers on the wan side as well as the lan side.

## configure asterisk

the dialplan:

```
[lab]
exten => 101,1,Dial(PJSIP/101,60)
exten => 102,1,Dial(PJSIP/102,60)

; dial-up server
exten => 555,1,Dial(PJSIP/server,60)

; echo test for a regular phone
exten => 600,1,Answer()
 same => n,Echo()
```

the transport in `pjsip.conf`:

```
[transport-udp]
type=transport
protocol=udp
bind=0.0.0.0:5060
; cover every docker network asterisk is on
local_net=172.16.0.0/12
; sip uses the ata's lan side
external_signaling_address=192.168.99.198
; audio comes from the ata's wan side
external_media_address=10.0.2.163
```

## run the software modem

extension 555 is [D-Modem](https://github.com/synexo/D-Modem), which connects a smartlink softmodem driver to a sip call. it behaves like a serial modem, so `pppd` can answer on it. this limits it to v.32bis, 4800 to 14400 bps:

```
AT+MS=132,1,4800,14400
```

`pppd` assigns the laptop `10.64.0.2` and checks the login with ms-chapv2. a web server on `10.64.0.1` serves the demo page.

load the ppp module on the docker host after each boot. without it, the modems connect but the login fails:

```shell
sudo modprobe ppp_async
```

D-Modem includes a precompiled binary from the original driver. i build it from pinned commits, compile with networking off, and run it in a container with no route to the internet.

## dial from the laptop

1. connect the laptop's modem jack to **phone 1** on the ata.
2. create a dial-up connection in windows with the number `555` and the ppp username and password.
3. dial, then open `http://10.64.0.1/`.

on my first successful call, the modems negotiated for 29 seconds and the login finished about 3 seconds later. the call was still up after 18 minutes.

## fix error 678: the call connects with no audio

my first calls from the laptop failed with error 678, "the remote computer did not respond". the server's modem answered, received digital silence, and hung up after 6.5 seconds. there were two causes:

- **asterisk advertised a docker address.** it told the ata to send audio to `172.18.0.2`, which is only reachable inside docker. asterisk substitutes the external address only when its own address is in `local_net`, and i had listed one of its two docker networks.
- **the ata sends audio from its wan port,** even when sip uses the lan side. set `external_media_address` to an address the ata can reach through wan.

a test client inside docker doesn't catch either problem, because its audio never leaves docker.

## references

- [dial-up pool guide](https://dogemicrosystems.ca/wiki/Dial-up_pool)
- [innomedia administrator guide (pdf)](https://dogemicrosystems.ca/pub/innomedia/MTA-6328-2Re/AdministratorGuide-IP-Devices-v1.1.pdf)
- [D-Modem](https://github.com/synexo/D-Modem)
