# MQTT
## Send
### Set
Payload: Color as #RRGGBB <br>
Topics: <br>
{Mqtt Pre Topic}/set/all <br>
{Mqtt Pre Topic}/set/keyboard/all <br>
{Mqtt Pre Topic}/set/keyboard/key/{Key} <br>
{Mqtt Pre Topic}/set/keyboard/grid/{row}/{column} <br>
{Mqtt Pre Topic}/set/keyboard/zone/{ZoneIndex} <br>
{Mqtt Pre Topic}/set/keypad/all <br>
{Mqtt Pre Topic}/set/keypad/grid/{row}/{column} <br>
{Mqtt Pre Topic}/set/mouse/all <br>
{Mqtt Pre Topic}/set/mouse/gridled/{GridLed} <br>
{Mqtt Pre Topic}/set/mouse/grid/{row}/{column} <br>
{Mqtt Pre Topic}/set/mousepad/all <br>
{Mqtt Pre Topic}/set/mousepad/index/{Index} <br>
{Mqtt Pre Topic}/set/headset/all <br>
{Mqtt Pre Topic}/set/headset/index/{Index} <br>
{Mqtt Pre Topic}/set/link/all <br>
{Mqtt Pre Topic}/set/link/index/{Index} <br>

## Receiver<br> 
### State<br>
{Mqtt Pre Topic}/state -> (online / offline)<br>
### Response<br>
{Mqtt Pre Topic}/state/... -> #RRGBB (like [set](#set))<br>
### Errors
{Mqtt Pre Topic}/ERROR