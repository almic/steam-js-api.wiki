Check out the supported interfaces by clicking the links below or on the side bar.

## Supported Interfaces
#### [IEconService](https://github.com/almic/steam-js-api/wiki/IEconService)
* [GetTradeHistory](https://github.com/almic/steam-js-api/wiki/IEconService#GetTradeHistory)
* [GetTradeStatus](https://github.com/almic/steam-js-api/wiki/IEconService#GetTradeStatus)

#### [IPlayerService](https://github.com/almic/steam-js-api/wiki/IPlayerService)
* [GetBadges](https://github.com/almic/steam-js-api/wiki/IPlayerService#GetBadges)
* [GetCommunityBadgeProgress](https://github.com/almic/steam-js-api/wiki/IPlayerService#GetCommunityBadgeProgress)
* [GetOwnedGames](https://github.com/almic/steam-js-api/wiki/IPlayerService#GetOwnedGames)
* [GetRecentlyPlayedGames](https://github.com/almic/steam-js-api/wiki/IPlayerService#GetRecentlyPlayedGames)
* [GetSteamLevel](https://github.com/almic/steam-js-api/wiki/IPlayerService#GetSteamLevel)

#### [ISteamEconomy](https://github.com/almic/steam-js-api/wiki/ISteamEconomy)
* [GetAssetClassInfo](https://github.com/almic/steam-js-api/wiki/ISteamEconomy#GetAssetClassInfo)
* [GetAssetPrices](https://github.com/almic/steam-js-api/wiki/ISteamEconomy#GetAssetPrices)

#### [ISteamUser](https://github.com/almic/steam-js-api/wiki/ISteamUser)
* [GetFriendList](https://github.com/almic/steam-js-api/wiki/ISteamUser#GetFriendList)
* [GetPlayerBans](https://github.com/almic/steam-js-api/wiki/ISteamUser#GetPlayerBans)
* [GetPlayerSummaries](https://github.com/almic/steam-js-api/wiki/ISteamUser#GetPlayerSummaries)
* [GetUserGroupList](https://github.com/almic/steam-js-api/wiki/ISteamUser#GetUserGroupList)
* [ResolveVanityURL](https://github.com/almic/steam-js-api/wiki/ISteamUser#ResolveVanityURL)

#### [ISteamUserStats](https://github.com/almic/steam-js-api/wiki/ISteamUserStats)
* [GetGlobalAchievement...](https://github.com/almic/steam-js-api/wiki/ISteamUserStats#GetGlobalAchievementPercentagesForApp)
* [GetNumberOfCurrentPlayers](https://github.com/almic/steam-js-api/wiki/ISteamUserStats#GetNumberOfCurrentPlayers)
* [GetPlayerAchievements](https://github.com/almic/steam-js-api/wiki/ISteamUserStats#GetPlayerAchievements)
* [GetSchemaForGame](https://github.com/almic/steam-js-api/wiki/ISteamUserStats#GetSchemaForGame)
* [GetUserStatsForGame](https://github.com/almic/steam-js-api/wiki/ISteamUserStats#GetUserStatsForGame)

#### [Special](https://github.com/almic/steam-js-api/wiki/Special)
* [GetGroupInfo](https://github.com/almic/steam-js-api/wiki/Special#GetGroupInfo)

#### [CSGO](https://github.com/almic/steam-js-api/wiki/CSGO)
* [GetGameMapsPlaytime](https://github.com/almic/steam-js-api/wiki/CSGO#GetGameMapsPlaytime)
* [GetGameServersStatus](https://github.com/almic/steam-js-api/wiki/CSGO#GetGameServersStatus)

#### Stats
* [CSGO](https://github.com/almic/steam-js-api/wiki/Stats-CSGO)

## FAQ

### Unsupported Interfaces?
> If there's something you can't find, then it likely isn't officially supported yet. But I have the solution! Just follow this simple example and you can still quickly access the interface.
> 
> ```javascript
> api.request('ISteamNews/GetNewsForApp/v2', {appid: '730'}, res => {
>     if (res.error) {
>         console.error(res.error)
>         console.error(`Data: ${res.data}`)
>         return
>     }
> 
>     items = res.data.newsitems
> })
> ```

### Extra Files/ Scripts?
> For the real attentive people, this repository has some scripts I wrote myself to streamline some development tasks. Obviously, these aren't included in the installed NPM package. Feel free to use them if you want, they come under the exact same license as everything else.