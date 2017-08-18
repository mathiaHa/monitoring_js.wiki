### Deploy a background application for windows iot core
1. Install:
[https://marketplace.visualstudio.com/items?itemName=MicrosoftIoT.WindowsIoTCoreProjectTemplatesforVS15](https://marketplace.visualstudio.com/items?itemName=MicrosoftIoT.WindowsIoTCoreProjectTemplatesforVS15)
2. Create a new project:
```
C# (or Javascript) > Windows IoT Core > background app (universal plateform) 
```
3. Install the remote debugeger for VS 2017, [Outils de contrôle à distance de Visual Studio 2017](https://www.visualstudio.com/fr/downloads/). 
4. Remove the appX file from windows device portale before each new deployment:
```
MyApp > Actions > Uninstall
```
![Uninstall application](https://camo.githubusercontent.com/cb34146aa49f7795c430c3553030ff55e189542e/68747470733a2f2f6a6572656d796c696e647361796e692e66696c65732e776f726470726573732e636f6d2f323031372f30342f73637265656e73686f742d313439333530303836372e706e67)
5. Activate the remote debugger on windows on:
```
 windows device portal > Debug > Debug settings > Start VS remote debugger
```
![remote debugger](https://az835927.vo.msecnd.net/sites/iot/Resources/images/Console/device_portal_start_debugger.png)
and copy the Ip adress and the port (e.g. 10.1.200.64:8116) and paste it in the distant machine name in VS 2017. Set the **authentification at None**:
```
project > Properties > Debugging > remote machine > Machine name
```
![remote machine name UI](https://az835927.vo.msecnd.net/sites/iot/Resources/images/AppDeployment/cpp-debug-project-properties.PNG)

### References
* https://www.visualstudio.com/fr/downloads/
* https://developer.microsoft.com/en-us/windows/iot/docs/appdeployment
* https://stackoverflow.com/questions/42975570/remote-deploy-debug-visual-studio-2017-net-core
* https://developer.microsoft.com/en-us/windows/iot/samples/helloblinkynode