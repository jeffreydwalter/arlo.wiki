# Frequently Asked Questions

**1.** How do I get my Arlo Q cameras using the GetDevices() method? <br>
**A.** Arlo Q cameras are not a camera or a basestation, they are both. As such, Netgear gave them their own type of `arloq` or `arloqs`. <br> If you have Arlo Q cameras you will need to use the one of these two types to get them using GetDevices(). <br>

This can be done like so: ```cameras = GetDevices("arloq") or cameras = GetDevices("arloqs")``` <br>
Objects of type "arloq" or "arloqs" can be passed to functions requiring an object of type `camera` or `basestation`. If the method requires both a `camera` and `basestation`, pass the same `arloq` object to both parameters.
