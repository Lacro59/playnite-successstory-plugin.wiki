There is many way to configure Steam Achievements:
* With the API key & public profile
* With the API key & private profile
* Without the API key & public profile
* Without the API key & private profile


##  The API key 

The API key must be defined in the settings of the **SteamLibrary** plugin.  
![](https://i.imgur.com/uInTVSY.png)

You can get your API key: https://steamcommunity.com/dev/apikey


## Profile public

To set up your Steam profile in public: https://steamcommunity.com/my/edit/settings  
![](https://i.imgur.com/zFzuMDQ.png)

This is necessary to retrieve certain information through the Steam API: https://partner.steamgames.com/doc/webapi/ISteamUserStats


## Without the API key

If you don't have an API key, you must indicate it in the plugin settings.  
![](https://i.imgur.com/tWuppWj.png)


## Private profile

If your profil is private, you have two steps to do.
* Indicate in plugin settings.  
![](https://i.imgur.com/CiNViHY.png)
* You must use the _Authenticate_ method in the **SteamLibrary** plugin (even if you are already authenticated).    
![](https://i.imgur.com/qIOjoMH.png)