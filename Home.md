# PoSHue

This page on the wiki will act as a kind of index permitting quick visibility of the methods and properties available in each of the classes included within the PoSHue...module (classes!).

## HueFactory Class

This is the base class which all other classes inherit. It provides basic methods for error handling, building request parameters and for interactions with the Philips Hue Remote API for the purposes of refreshing expired access tokens.

```
OverloadDefinitions
-------------------
HueFactory new()
```

```
   TypeName: HueFactory

Name                           MemberType Definition
----                           ---------- ----------
Equals                         Method     bool Equals(System.Object obj)
ExportAccessTokenToJson        Method     string ExportAccessTokenToJson()
GetHashCode                    Method     int GetHashCode()
GetRemoteApiUsage              Method     psobject GetRemoteApiUsage()
GetType                        Method     type GetType()
RefreshAccessToken             Method     psobject RefreshAccessToken(string ExistingExpiredAccessToken, string ExistingValidRefreshToken, int ExpiryUnixTimeStamp)
ResolvePs51HttpsCompatibility  Method     void ResolvePs51HttpsCompatibility()
ToString                       Method     string ToString()
RemoteApiAccessToken           Property   string RemoteApiAccessToken {get;set;}
RemoteApiAccessTokenExpiryDate Property   int RemoteApiAccessTokenExpiryDate {get;set;}
RemoteApiRefreshToken          Property   string RemoteApiRefreshToken {get;set;}
```

## [HueBridge Class](HueBridgeClass)

Inherits all methods and properties from the HueFactory class. This class offers methods for obtaining information about all lights, groups and sensors on the bridge. It can also be used to obtain new "whitelist" entries and remove old ones.

```
OverloadDefinitions
-------------------
HueBridge new(string Bridge)
HueBridge new(string Bridge, string APIKey)
HueBridge new(string RemoteApiAcccessToken, bool RemoteSession)
HueBridge new(string RemoteApiAcccessToken, string APIKey, bool RemoteSession)
```

```
   TypeName: HueBridge

Name                           MemberType Definition
----                           ---------- ----------
Equals                         Method     bool Equals(System.Object obj)
ExportAccessTokenToJson        Method     string ExportAccessTokenToJson()
GetAllGroups                   Method     psobject GetAllGroups()
GetAllLights                   Method     psobject GetAllLights()
GetAllLightsObject             Method     psobject GetAllLightsObject(), psobject GetAllLightsObject(switch Objects)
GetAllSensors                  Method     psobject GetAllSensors()
GetBridgeConfig                Method     psobject GetBridgeConfig()
GetHashCode                    Method     int GetHashCode()
GetLightNames                  Method     array GetLightNames()
GetNewAPIKey                   Method     string GetNewAPIKey()
GetRemoteApiUsage              Method     psobject GetRemoteApiUsage()
GetType                        Method     type GetType()
GetWhitelistEntry              Method     psobject GetWhitelistEntry()
RefreshAccessToken             Method     psobject RefreshAccessToken(string ExistingExpiredAccessToken, string ExistingValidRefreshToken, int ExpiryUnixTimeStamp)
RemoveWhitelistEntry           Method     psobject RemoveWhitelistEntry(string WhitelistEntry)
ResolvePs51HttpsCompatibility  Method     void ResolvePs51HttpsCompatibility()
SetHueScene                    Method     void SetHueScene(string SceneID)
ToggleAllLights                Method     void ToggleAllLights(LightState State)
ToString                       Method     string ToString()
APIKey                         Property   string APIKey {get;set;}
ApiUri                         Property   string ApiUri {get;set;}
BridgeIP                       Property   ipaddress BridgeIP {get;set;}
RemoteApiAccessToken           Property   string RemoteApiAccessToken {get;set;}
RemoteApiAccessTokenExpiryDate Property   int RemoteApiAccessTokenExpiryDate {get;set;}
RemoteApiRefreshToken          Property   string RemoteApiRefreshToken {get;set;}
```

## HueLight Class

Inherits all methods and properties from the HueFactory class. This class provides all of the controls you would typically associate with Hue lights, setting colour temperature, brightness, colour, saturation, turning the lights on and off or having them perform "breathe" actions. Methods to convert colours from RGB to CIE colour space are also provided.

Note that the most utilised methods such as `SetHueLight` and `SetHueLightTransition` have multiple overloads, specifically for setting just brightness, brightness and colour temperature, brightness and XY...etc and can therefore be used for more than a single purpose.

```
OverloadDefinitions
-------------------
HueLight new(string Name, ipaddress Bridge, string APIKey)
HueLight new(int LightId, ipaddress Bridge, string APIKey)
HueLight new(string Name, string RemoteApiAcccessToken, string APIKey, bool RemoteSession)
HueLight new(int LightId, string RemoteApiAcccessToken, string APIKey, bool RemoteSession)
```

```
   TypeName: HueLight

Name                           MemberType Definition
----                           ---------- ----------
Breathe                        Method     void Breathe(AlertType AlertEffect)
Equals                         Method     bool Equals(System.Object obj)
ExportAccessTokenToJson        Method     string ExportAccessTokenToJson()
GamutTriangles                 Method     hashtable GamutTriangles(Gamut GamutID)
GetHashCode                    Method     int GetHashCode()
GetRemoteApiUsage              Method     psobject GetRemoteApiUsage()
GetType                        Method     type GetType()
RefreshAccessToken             Method     psobject RefreshAccessToken(string ExistingExpiredAccessToken, string ExistingValidRefreshToken, int ExpiryUnixTimeStamp)
ResolvePs51HttpsCompatibility  Method     void ResolvePs51HttpsCompatibility()
RGBtoXYZ                       Method     hashtable RGBtoXYZ(System.Drawing.Color Colour)
SetHueLight                    Method     string SetHueLight(int Brightness), string SetHueLight(int Brightness, float X, float Y), string SetHueLight(int Brightness, int ColourTemperature), string SetHueLight(int Brightness, int Hue, int Saturation)
SetHueLightTransition          Method     string SetHueLightTransition(int Brightness, float X, float Y, uint16 TransitionTime), string SetHueLightTransition(int Brightness, int ColourTemperature, uint16 TransitionTime), string SetHueLightTransition(int Brightness, int Hue, int Saturation, uint16 TransitionTime)
SwitchHueLight                 Method     void SwitchHueLight(), void SwitchHueLight(LightState State), void SwitchHueLight(LightState State, bool Transition)
ToString                       Method     string ToString()
xybForModel                    Method     hashtable xybForModel(System.Object ConvertedXYZ, System.Object TargetGamut)
xyForModel                     Method     hashtable xyForModel(System.Object xy, System.Object Gamut)
AlertEffect                    Property   AlertType AlertEffect {get;set;}
APIKey                         Property   string APIKey {get;set;}
ApiUri                         Property   string ApiUri {get;set;}
BridgeIP                       Property   ipaddress BridgeIP {get;set;}
Brightness                     Property   int Brightness {get;set;}
ColourMode                     Property   ColourMode ColourMode {get;set;}
ColourTemperature              Property   int ColourTemperature {get;set;}
Hue                            Property   int Hue {get;set;}
JSON                           Property   string JSON {get;set;}
Light                          Property   string Light {get;set;}
LightFriendlyName              Property   string LightFriendlyName {get;set;}
On                             Property   bool On {get;set;}
Reachable                      Property   bool Reachable {get;set;}
RemoteApiAccessToken           Property   string RemoteApiAccessToken {get;set;}
RemoteApiAccessTokenExpiryDate Property   int RemoteApiAccessTokenExpiryDate {get;set;}
RemoteApiRefreshToken          Property   string RemoteApiRefreshToken {get;set;}
Saturation                     Property   int Saturation {get;set;}
XY                             Property   hashtable XY {get;set;}
```

## HueGroup Class

Inherits all methods and properties from the HueFactory class. This class offers the ability to create and control groups, create rooms etc.

```
OverloadDefinitions
-------------------
HueGroup new(string Bridge, string API)
HueGroup new(string Name, string Bridge, string API)
HueGroup new(int GroupId, string Bridge, string API)
HueGroup new(string RemoteApiAcccessToken, string APIKey, bool RemoteSession)
HueGroup new(int GroupId, string RemoteApiAcccessToken, string APIKey, bool RemoteSession)
HueGroup new(string Name, string RemoteApiAcccessToken, string APIKey, bool RemoteSession)
```

```
   TypeName: HueGroup

Name                           MemberType Definition
----                           ---------- ----------
CreateLightGroup               Method     void CreateLightGroup(string GroupName, string[] LightID), void CreateLightGroup(string GroupName, RoomClass RoomClass, string[] LightID)
DeleteLightGroup               Method     string DeleteLightGroup(), string DeleteLightGroup(string GroupName)
EditHueGroup                   Method     void EditHueGroup(string Name, string[] LightIDs)
Equals                         Method     bool Equals(System.Object obj)
ExportAccessTokenToJson        Method     string ExportAccessTokenToJson()
GetHashCode                    Method     int GetHashCode()
GetLightGroups                 Method     psobject GetLightGroups()
GetRemoteApiUsage              Method     psobject GetRemoteApiUsage()
GetType                        Method     type GetType()
RefreshAccessToken             Method     psobject RefreshAccessToken(string ExistingExpiredAccessToken, string ExistingValidRefreshToken, int ExpiryUnixTimeStamp)
ResolvePs51HttpsCompatibility  Method     void ResolvePs51HttpsCompatibility()
SetHueGroup                    Method     string SetHueGroup(int Brightness), string SetHueGroup(int Brightness, float X, float Y), string SetHueGroup(int Brightness, int ColourTemperature), string SetHueGroup(int Brightness, int Hue, int Saturation)
SwitchHueGroup                 Method     void SwitchHueGroup(), void SwitchHueGroup(LightState State), void SwitchHueGroup(LightState State, bool Transition)
ToString                       Method     string ToString()
AlertEffect                    Property   AlertType AlertEffect {get;set;}
AllOn                          Property   bool AllOn {get;set;}
AnyOn                          Property   bool AnyOn {get;set;}
APIKey                         Property   string APIKey {get;set;}
ApiUri                         Property   string ApiUri {get;set;}
BridgeIP                       Property   ipaddress BridgeIP {get;set;}
Brightness                     Property   int Brightness {get;set;}
ColourMode                     Property   ColourMode ColourMode {get;set;}
ColourTemperature              Property   int ColourTemperature {get;set;}
Group                          Property   string Group {get;set;}
GroupClass                     Property   RoomClass GroupClass {get;set;}
GroupFriendlyName              Property   string GroupFriendlyName {get;set;}
GroupType                      Property   string GroupType {get;set;}
Hue                            Property   int Hue {get;set;}
JSON                           Property   string JSON {get;set;}
Lights                         Property   array Lights {get;set;}
On                             Property   bool On {get;set;}
RemoteApiAccessToken           Property   string RemoteApiAccessToken {get;set;}
RemoteApiAccessTokenExpiryDate Property   int RemoteApiAccessTokenExpiryDate {get;set;}
RemoteApiRefreshToken          Property   string RemoteApiRefreshToken {get;set;}
Saturation                     Property   int Saturation {get;set;}
XY                             Property   hashtable XY {get;set;}
```

## [HueSensor Class](HueSensorClass)

Inherits all methods and properties from the HueFactory class. This class allows you to obtain data from the HueSensors (currently I'm only aware of the IR sensor). Since the properties that each sensor has may differ, this is a fairly generic class which simply places data in to variables which you can access to make other logic decisions. You may also switch sensors on or off.

```
OverloadDefinitions
-------------------
HueSensor new(string Bridge, string API)
HueSensor new(string Name, string Bridge, string APIKey)
HueSensor new(string RemoteApiAcccessToken, string APIKey, bool RemoteSession)
HueSensor new(string Name, string RemoteApiAcccessToken, string APIKey, bool RemoteSession)
```

```
   TypeName: HueSensor

Name                           MemberType Definition
----                           ---------- ----------
Equals                         Method     bool Equals(System.Object obj)
ExportAccessTokenToJson        Method     string ExportAccessTokenToJson()
GetAllSensors                  Method     psobject GetAllSensors()
GetHashCode                    Method     int GetHashCode()
GetRemoteApiUsage              Method     psobject GetRemoteApiUsage()
GetSensorNames                 Method     array GetSensorNames()
GetStatus                      Method     void GetStatus()
GetType                        Method     type GetType()
RefreshAccessToken             Method     psobject RefreshAccessToken(string ExistingExpiredAccessToken, string ExistingValidRefreshToken, int ExpiryUnixTimeStamp)
ResolvePs51HttpsCompatibility  Method     void ResolvePs51HttpsCompatibility()
SwitchHueSensorState           Method     psobject SwitchHueSensorState(bool State)
ToString                       Method     string ToString()
APIKey                         Property   string APIKey {get;set;}
ApiUri                         Property   string ApiUri {get;set;}
BridgeIP                       Property   ipaddress BridgeIP {get;set;}
Data                           Property   psobject Data {get;set;}
RemoteApiAccessToken           Property   string RemoteApiAccessToken {get;set;}
RemoteApiAccessTokenExpiryDate Property   int RemoteApiAccessTokenExpiryDate {get;set;}
RemoteApiRefreshToken          Property   string RemoteApiRefreshToken {get;set;}
Sensor                         Property   string Sensor {get;set;}
SensorFriendlyName             Property   string SensorFriendlyName {get;set;}
```

# HueScene Class

Inherits all methods and properties from the HueFactory class. This class allows you to list scenes and recall them as well as specifically set them. It is currently incomplete.

```
OverloadDefinitions
-------------------
HueScene new(string Bridge, string API)
HueScene new(string Name, string Bridge, string APIKey)
HueScene new(string RemoteApiAcccessToken, string APIKey, bool RemoteSession)
HueScene new(string Name, string RemoteApiAcccessToken, string APIKey, bool RemoteSession)
```

```
   TypeName: HueScene

Name                           MemberType Definition
----                           ---------- ----------
Equals                         Method     bool Equals(System.Object obj)
ExportAccessTokenToJson        Method     string ExportAccessTokenToJson()
GetAllScenes                   Method     psobject GetAllScenes()
GetAllScenesObject             Method     psobject GetAllScenesObject()
GetHashCode                    Method     int GetHashCode()
GetRemoteApiUsage              Method     psobject GetRemoteApiUsage()
GetSceneNames                  Method     array GetSceneNames()
GetStatus                      Method     void GetStatus()
GetType                        Method     type GetType()
RefreshAccessToken             Method     psobject RefreshAccessToken(string ExistingExpiredAccessToken, string ExistingValidRefreshToken, int ExpiryUnixTimeStamp)
ResolvePs51HttpsCompatibility  Method     void ResolvePs51HttpsCompatibility()
SetHueScene                    Method     psobject SetHueScene(string SceneID)
ToString                       Method     string ToString()
APIKey                         Property   string APIKey {get;set;}
ApiUri                         Property   string ApiUri {get;set;}
BridgeIP                       Property   ipaddress BridgeIP {get;set;}
Data                           Property   psobject Data {get;set;}
RemoteApiAccessToken           Property   string RemoteApiAccessToken {get;set;}
RemoteApiAccessTokenExpiryDate Property   int RemoteApiAccessTokenExpiryDate {get;set;}
RemoteApiRefreshToken          Property   string RemoteApiRefreshToken {get;set;}
Scene                          Property   string Scene {get;set;}
SceneFriendlyName              Property   string SceneFriendlyName {get;set;}
```