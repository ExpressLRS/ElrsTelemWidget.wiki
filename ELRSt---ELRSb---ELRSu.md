## Bind on a switch 

ELRSt allows any switch to be used as a bind / unbind button which can be used to transfer ownership of a drone, airplane, car, or helicopter to another ExpressLRS user. This works on colorlcd radios (e.g. TX16s MK II) as well as B&W radios (e.g. Boxer).

Binding is a one-time process to associate the transmitter module with a receiver. This information is stored on the RX and binding is not needed on every power up. The state of the receiver can be determined by looking at its LED. Slow blink, 1x a second = receiver is bound and looking for a connection. Quick double blink = receiver is in bind mode, waiting for a bind command from the TX.

### Requirements

* ExpressLRS 3.4 or greater on both the TX and RX
* EdgeTX 2.6 or greater (color or B&W)

### Use

* Install the lua scripts as described on the [[Home]] page
* On your EdgeTX handset, navigate to the "Special Functions" page either in the Model setup (MODEL key), or the "Global Functions" in the System menu (SYS key).
* Add a new function
  * The first column is the switch to be attached to the Bind function
  * The second column should be "Lua" or "Lua Script"
  * The third column should allow you to select ELRSt if the script is installed properly
  * Fourth column should be set to 1x, or "Repeat: 1x" on colorlcd. Do not use "On" as that will keep unbinding your receiver 
  * Fifth column should be a check, or "Enabled" on colorlcd

Krhom has a great video showing how to set this up as well [Lending Your FPV Quads (the easy way) - Youtube](https://youtu.be/OHyiFWoKWpA?si=XPj5wclpshrn53cm)

### ELRSt Behavior

If a receiver is connected, triggering the script with your selected switch will put the receiver into bind mode. If there is no receiver connected, the TX will send a bind command to attempt to bind to a waiting receiver.

### ExpressLRS Bind Behavior 

The bind behavior of the receiver is slightly different depending on the "Bind Storage" configuration option of the receiver, configured via the main ExpressLRS lua script:

* Persistent (default) - Using this script will **transfer** the receiver to the TX that binds with it. That association is permanent unless the receiver is put into bind mode to transfer it again.
* Volatile - The receiver will only stay bound to this transmitter as long as it is powered. The bind will never be stored.
* Returnable - If a "returnable" receiver is unbound from its flashed bind phrase, it can be bound to another TX (the guest TX) and that binding will persist across power cycles. If the returnable receiver is unbound from a guest TX, the binding will return to the original owner. However, the receiver must be power cycled after unbinding to allow a new connection. This safeguard is to prevent a guest from unbinding while the original owner may be flying at the time and immediately taking control of a second model inadvertently. The RX must have a flashed bindphrase for "Returnable" mode to work-- editing the bind phrase in the webui or only performing a traditional binding does not have a flashed phrase to return to.

### Options

Dedicated Bind / Unbind special functions may be assigned instead of using the Binding Toggle script (ELRSt)

* ELRSb - Bind. Force TX to send Bind command
* ELRSu - Unbind. Force RX to enter Bind mode (only if connected obviously)
* ELRSt - Toggle. Enter Bind mode if connected, send Bind command if not connected
