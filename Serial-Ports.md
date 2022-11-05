
`serialX = device [parameter:value]`

device can be: `dummy` | `modem` | `nullmodem` | `directserial`

parameter is: `irq`

parameters:

for directserial: `realport` (required), `rxdelay` (optional).

for modem: `listenport` `sock` (all optional)

for nullmodem: `server` `rxdelay` `txdelay` `telnet` `usedtr` `transparent` `port` `inhsocket` `sock` (all optional).

## Defaults

```
serial1=dummy
serial2=dummy
serial3=disabled
serial4=disabled
```

## Examples

An example of how to configure an actual serial port for I/O use:
```
serial1=directserial realport:com1
```

## nullmodem options 

`sock:1`

* Setting to 1 enables enet on the port, otherwise TCP.

`usedtr:1`

* The nullmodem will

1. when it is client connect to the server not immediately but as soon as a modem-aware application is started (DTR is switched on).
2. only receive data when DTR is on.

`transparent:1`

* don't add handshake control.

* handshake control: if `transparent` is 0 or default (and not overridden by another mode), dosbox will include flow control pin changes (DTR and RTS) in the sent nullmodem stream and interpret similar received signals as DSR and CTS pin changes. Also it can include "Line Control Break" signals [todo: when are these used?]

`telnet:1`

* interpret telnet commands.

`rxdelay:`

* How many milliseconds to wait before causing an overflow when the application is unresponsive.
* default: rxdelay:50
* max value: rxdelay:10000

`txdelay:`

* How many milliseconds to wait before sending data. This reduces network overhead quite a lot.
* default: `txdelay:12`
* max value: `txdelay:500`

`port`

* port is for both server and client
* 1 to 65535
* default: `port:23`

`inhsocket:1`

* socket inheritance (client-alike)
