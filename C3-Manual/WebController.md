### WebController - scripts, usage, tips & tricks.

dodać coś o skryptach RestartWebController.cmd i StartWebController.cmd.


run from soucres (in Backend folder)
```
cd Src/WebController/Backend
dotnet run [-c Release]
```
run on custom (multiple) address:port, use https
```
dotnet run --urls="http://192.168.183.1:8080;https://192.168.183.1:8443"
```
Compile
```
cd Src/WebController/Backend
dotnet publish -c Release
```
run compiled (in publish folder)
```
cd Bin/WebController/Release/netcoreapp2.2/publish
# edit appsettings.json : Point Customizer.payloadTemplateDir to directory with c3 gateway and relay binaries eg: "../../../.."
dotnet C3WebController.dll --urls="http://192.168.183.1:8080;https://192.168.183.1:8443"
```

_Warning_ : After restarting the WebController with `RestartWebController.cmd` or deleting the `C3API.db` file **only** new gateways (started without `GatewaySnapshot.json`) can be connected to the WebController. Otherwise WebController will not register the gatewaym, and start logging errors.

Note: - Explicitly state somewhere about that Gateway <-> Controller port need not be forwarded/opened if both run on the same machine.
