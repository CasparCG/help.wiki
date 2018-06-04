# How to use iVGA
* Install [NewTek Network Video Send.exe](http://new.tk/NetworkSendRedist).
* Configure the CasparCG Server to use a Newtek iVGA output. 

```
<consumers>
  <newtek-ivga>
    <channel-layout>stereo [mono|stereo|dts|dolbye|dolbydigital|smpte|passthru]</channel-layout>
    <provide-sync>true [true|false]</provide-sync>
  </newtek-ivga>
</consumers>
```

# How to use NDI
* Install [NewTek Network Video Send.exe](http://new.tk/NetworkSendRedist).
* Install [NewTek NDI AirSend Updater.exe](http://pages.newtek.com/NDI-Upgrader-Download-Link.html).
* Restart your PC.
* Configure the CasparCG Server to use a Newtek iVGA output.
  _(Even though it says iVGA, it will actually be outputting NDI thanks to the updated AirSend DLLs)_.

```
<consumers>
  <newtek-ivga />
</consumers>
```
You can test using the _Video Monitor_ program that comes with the [NDI SDK](https://www.newtek.com/ndi/sdk/).
