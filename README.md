# ASF-armv6
An armv6 build of ArchiSteamFarm which could run on raspberrypi 1b+

 [Download](https://nightly.kanojo.pp.ua/ASF-armv6)
 
## Build image

Builds run in [`sffxzzp/dotnet-armv6`](https://hub.docker.com/r/sffxzzp/dotnet-armv6), a `linux/amd64` image with the .NET SDK and the `linux-armv6` runtime/host packages preinstalled, so ARMv6 output can be produced on any x86_64 machine or CI runner:

```bash
docker run --rm -w "$PWD" -v "$PWD":"$PWD" sffxzzp/dotnet-armv6:11.0.0 ./cc.sh
```

Tags are `8.0.0` / `9.0.0` / `10.0.0` / `11.0.0`; current ASF targets `net11.0`, so use `11.0.0`. See the [Docker Hub page](https://hub.docker.com/r/sffxzzp/dotnet-armv6) for the required flags (`-r linux-armv6`, pinned runtime versions) and the `npm` step needed for ASF-ui.

 ## Screenshots
![1](pic/1.jpg)

![2](pic/2.jpg)
