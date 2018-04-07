# HueBridge Class

You can use the `[HueBridge]` class to get a whitelist entry (username) from your bridge. You use the whitelist entry as a username and password combination of sorts that you send to the bridge every time you want to control lights, groups or sensors. The bridge knows it has issued this whitelist entry and so permits the activity being requested.

Since you need a whitelist entry before you can do anything, you must request one from the bridge. You'll no doubt recall the process you went through when you first got your Hue system where you had to press the link button on the bridge before your application could use it. Pressing the link button effectively puts the Bridge in a state where when the correct command is received, it issues a whitelist entry and stores it. The response to the command contains the whitelist entry such that the application that requested it can store it. PoSHue can do the same thing however, since the whitelist entry is not stored in memory, you should record it.

## **A note on the demos below.**

The "API key" referred to in the examples below **is** the whitelist entry which you use to control your lights, groups and sensors - this whitelist entry is a long living object, stored by the bridge and you only need to create it once. You can then use it together with an Access Token via the [Remote API](RemoteAPI) or against the Local API (bridge on your LAN).

**The demos show use of `Add-Type -AssemblyName System.Drawing` - please ignore this as it is no longer required.**

## Get a whitelist entry using the Remote API
If you're using the Remote API, you can generate a username/whitelist entry using just the Access Token and a properly instantiated Bridge object to be used with the Remote API - to use this method, you need to get an [Access Token](RemoteAPI):

```powershell
$Bridge = [HueBridge]::new($RemoteAccessToken, $true)
$Bridge.GetNewApiKey() # Gets a new API key via the remote API.
```

## Get a whitelist entry using the Local API
If you are using the local API (on your LAN), you must press the link button and request a whitelist entry.

1. Get the IP address of your Bridge. The `[HueBridge]` class contains a static method (this means you can call it without instantiating the class) called `.FindHueBridge()`. 

   **NB**: Linux and Mac users, this method requires the use of a Plug and Play search so you will see a message advising the search will not work on your platform. Get the IP address of your Bridge using your router first, then skip to step 5.

2. This line only works on Windows. If you're using a Mac or Linux, you will need to discover your Bridge's IP address using your network or router. Windows users can run:

    ```powershell
    PS C:\>[HueBridge]::FindHueBridge()
    ```

3. Your computer will perform a search. The search is synchronous (means you need to wait for it to complete) and takes about 15-20 seconds to finish. The method finds all UPnP devices described as "Hue" on your LAN (Subnet) and returns those as a list, giving you the IP of your bridge. One might argue this should happen by default, after all, the Hue Bridge IP address may change in a DHCP network. Two reasons why I don't do this automagically: 1. Who says this is the only Hue Bridge in the network? 2. The method call is a blocking action and I've not tried to get PowerShell to do stuff asynchronously with a callback yet.

    ![alt-text](https://www.lewisroberts.com/wp-content/uploads/2016/04/findhuebridge-1.gif "FindHueBridge()")

4. Instantiate a `[HueBridge]` class using your discovered (or known) Bridge IP address. Substitue your own bridge's IP address obviously.

    ```powershell
    PS C:\>$Bridge = [HueBridge]::New('192.168.1.12')
    ```

5. Get the properties of the Bridge object.

    ```powershell
    PS C:\>$Bridge
    ```

6. You'll see just the IP address property for now.

    ![alt-text](https://www.lewisroberts.com/wp-content/uploads/2016/04/bridgeobject.gif "Bridge Object")

7. A whitelist entry is sent by PoSHue with every command and is _required_ in order to change any settings on the bridge. The only way to get the key is to press the link button on your bridge and then run the command:

    ```powershell
    PS C:\>$Bridge.GetNewAPIKey()
    ```

8. You should get a string of characters and digits back. Record the returned entry for future use of PoSHue.

    ![alt-text](https://www.lewisroberts.com/wp-content/uploads/2016/04/getapikey.gif "GetNewAPIKey()")<br/>
    *In the preceding demo I used an emulator to demonstrate how to get a key. You would substitute in your own bridge IP!*

9. Now that you have a whitelist entry stored in your bridge object, go ahead and get a list of the lights on the Bridge using:

    ```powershell
    PS C:\>$Bridge.GetLightNames()
    ```

    ![alt-text](https://www.lewisroberts.com/wp-content/uploads/2016/04/bridgegetlightnames.gif "GetLightNames()")

10. You should see a list (an array) of lights registered on the bridge. The Bridge uses numbers to refer to the lights - we humans aren't great at associating numbers with objects so it is possible to use the name of a light when using the other classes to control them, although if you prefer, you can also use the ID of the light.

11. If you look to see what's in the `$Bridge` variable again by itself, you'll see that the `APIKey` property is set there too. As part of obtaining the whitelist entry (known as the `APIKey` property inside PoSHue), PoSHue sets the property so you can start using it straight away. Remember, save your whitelist entry somewhere - a good idea is something like a text file that's automatically read in during profile load.

12. If you already have a whitelist entry, you can instantiate a `[HueBridge]` object immediately without having to request a new whitelist entry (you shouldn't generate new ones all the time, you only need the one and it can be used for all of the classes!). For example:

    ```powershell
    PS C:\>$Bridge = [HueBridge]::New('192.168.1.12', '38cbd1cbcac542f9c26ad393739b7')
    ```

13. If you are struggling with something or want to get an unabashed set of data (as a PowerShell `[PSObject]`) about your lights from the bridge, use:

    ```powershell
    PS C:\>$Bridge.GetAllLights()
    ```

    ![alt-text](https://www.lewisroberts.com/wp-content/uploads/2016/04/bridgegetlights.gif "GetAllLights()")

    You should of course assign the returned `[PSObject]` to a variable so that you can navigate it as you wish.

14. Now you can test everything by seeing if you can control your lights! To turn all Hue Lights on or off (all lights will become the same state). Use:

    ```powershell
    PS C:\>$Bridge.ToggleAllLights("On")
    PS C:\>$Bridge.ToggleAllLights("Off")
    ```