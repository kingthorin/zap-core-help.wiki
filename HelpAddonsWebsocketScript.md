# WebSocket Scripts #

## WebSocket Sender ##

WebSocket Sender scripts are called before forwarding the WebSocket message frame to the server or client and can access and change any WebSocket message that is proxied via ZAP.
They are initially disabled, to enable them right click the relevant script in the Scripts tree and select "enable".
A template script is provided which gives details of the methods and parameters supported.

## Fuzzer WebSocket Processor ##

Fuzzer WebSocket Processor scripts are called before forwarding a fuzzed WebSocket message to the client/server. The payloads will have already been injected at this point.
A template script is provided which gives details of the methods and parameters supported.