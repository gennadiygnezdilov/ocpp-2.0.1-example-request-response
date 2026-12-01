The OCPP 2.0.1 communication protocol between the charging station and the server (CSMS) is not as complicated as it can be described in the instructions and official documentation. In the manual, I describe sample requests - responses to the main commands of OCPP 2.0.1 (JSON over WebSocket). If you are developing new code, the number of methods will be enough to develop a stable release version. Every example in this repository is checked against the official OCPP 2.0.1 FINAL JSON schemas of the Open Charge Alliance.

Examples for the previous version: [ocpp-1.6J-example-request-response](https://github.com/gennadiygnezdilov/ocpp-1.6J-example-request-response)

----------

[php-ocpp-1.6J](https://github.com/gennadiygnezdilov/php-ocpp-1.6J) - My PHP code controls hundreds of charging stations around the world on a commercial basis since 2020 (Turkey, India, Norway, Kazakhstan, Brazil, South Africa, Russia). The PHP script successfully works with charging stations from manufacturers Schneider, ABB, Siemens, Wallbox, Teltonika, Grasen, Beny and many others. If you have questions or need help with the implementation of the OCPP server, write to me on Instagram: [Gennady Gnezdilov](https://www.instagram.com/gennadiy.gnezdilov/). I am always ready to help.

----------

### Connection

The charging station opens a WebSocket connection to the server. The station identity is the last part of the URL:

```
wss://csms.example.com/ocpp/CS-0001
Sec-WebSocket-Protocol: ocpp2.0.1
```

The server must answer with the same subprotocol `ocpp2.0.1`, otherwise the station closes the connection.

Security profiles:
- Profile 1 - HTTP Basic authentication over `ws://` (username - station identity, password - variable `BasicAuthPassword` of the component `SecurityCtrlr`)
- Profile 2 - HTTP Basic authentication over TLS `wss://`
- Profile 3 - TLS with a client certificate of the station

### Message format

```
CALL       [2,"<messageId>","<Action>",{payload}]
CALLRESULT [3,"<messageId>",{payload}]
CALLERROR  [4,"<messageId>","<errorCode>","<errorDescription>",{errorDetails}]
```

`messageId` is a unique string up to 36 characters, the response has exactly the same `messageId` as the request. Errors - [CallError.txt](CallError.txt).

### What changed compared to OCPP 1.6J

| OCPP 1.6J | OCPP 2.0.1 |
|---|---|
| `RemoteStartTransaction` | `RequestStartTransaction` + your own `remoteStartId` |
| `RemoteStopTransaction` | `RequestStopTransaction` |
| `StartTransaction`, `StopTransaction` | `TransactionEvent` (`Started`, `Ended`) |
| `MeterValues` during a transaction | `TransactionEvent` (`Updated`) |
| `transactionId` - integer from the server | `transactionId` - string from the charging station |
| `idTag` - string | `idToken` - object `{idToken, type}` |
| `connectorId` | `evseId` + `connectorId` (EVSE = charging point, it can have several connectors) |
| `StatusNotification` with `errorCode` | `StatusNotification` (`connectorStatus`) + `NotifyEvent` for faults |
| `ChangeConfiguration`, `GetConfiguration` | `SetVariables`, `GetVariables`, `GetBaseReport` (Device Model) |
| `Reset` `Soft` / `Hard` | `Reset` `OnIdle` / `Immediate` |
| `FormationViolation`, `OccurenceConstraintViolation` | `FormatViolation`, `OccurrenceConstraintViolation` |

### Files

Charging station -> server:
- [BootNotification](BootNotification.txt) - the station starts and registers
- [Heartbeat](Heartbeat.txt) - the station is online, time synchronization
- [StatusNotification](StatusNotification.txt) - status of a connector
- [Authorize](Authorize.txt) - check of an RFID card
- [TransactionEvent](TransactionEvent.txt) - start, meter values and end of a charging session
- [MeterValues](MeterValues.txt) - meter values outside a transaction
- [NotifyEvent](NotifyEvent.txt) - faults and alarms
- [NotifyReport](NotifyReport.txt) - report with the settings of the station
- [ReservationStatusUpdate](ReservationStatusUpdate.txt) - the reservation has expired

Server -> charging station:
- [RequestStartTransaction](RequestStartTransaction.txt) - start charging from the app
- [RequestStopTransaction](RequestStopTransaction.txt) - stop charging from the app
- [ChangeAvailability](ChangeAvailability.txt) - turn the charging station on or off
- [Reset](Reset.txt) - restart the station
- [UnlockConnector](UnlockConnector.txt) - unlock the cable
- [ReserveNow](ReserveNow.txt) - reserve an EVSE
- [CancelReservation](CancelReservation.txt) - cancel the reservation
- [TriggerMessage](TriggerMessage.txt) - ask the station to send a message now
- [SetVariables](SetVariables.txt) - change settings
- [GetVariables](GetVariables.txt) - read settings
- [GetBaseReport](GetBaseReport.txt) - get the list of all settings

Both directions:
- [DataTransfer](DataTransfer.txt) - vendor specific data
- [CallError](CallError.txt) - errors

The whole charging session step by step - [ChargingSessionFlow](ChargingSessionFlow.txt).

Official documentation: [Open Charge Alliance - OCPP](https://openchargealliance.org/protocols/open-charge-point-protocol/)
