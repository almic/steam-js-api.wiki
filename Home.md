Check out the supported interfaces by clicking the links below or on the side bar.

## Supported Interfaces
#### IPlayerService
* [GetBadges](https://github.com/almic/steam-js-api/wiki/IPlayerServices#GetBadges)
* [GetCommunityBadgeProgress](https://github.com/almic/steam-js-api/wiki/IPlayerServices#GetCommunityBadgeProgress)
* [GetOwnedGames](https://github.com/almic/steam-js-api/wiki/IPlayerServices#GetOwnedGames)
* [GetRecentlyPlayedGames](https://github.com/almic/steam-js-api/wiki/IPlayerServices#GetRecentlyPlayedGames)
* [GetSteamLevel](https://github.com/almic/steam-js-api/wiki/IPlayerServices#GetSteamLevel)

#### ISteamUser
* [GetFriendList](https://github.com/almic/steam-js-api/wiki/ISteamUser#GetFriendList)
* [GetPlayerBans](https://github.com/almic/steam-js-api/wiki/ISteamUser#GetPlayerBans)
* [GetPlayerSummaries](https://github.com/almic/steam-js-api/wiki/ISteamUser#GetPlayerSummaries)
* [GetUserGroupList](https://github.com/almic/steam-js-api/wiki/ISteamUser#GetUserGroupList)
* [ResolveVanityURL](https://github.com/almic/steam-js-api/wiki/ISteamUser#ResolveVanityURL)

#### ISteamUserStats
* [GetGlobalAchievement...](https://github.com/almic/steam-js-api/wiki/ISteamUserStats#GetGlobalAchievementPercentagesForApp)
* [GetNumberOfCurrentPlayers](https://github.com/almic/steam-js-api/wiki/ISteamUserStats#GetNumberOfCurrentPlayers)
* [GetPlayerAchievements](https://github.com/almic/steam-js-api/wiki/ISteamUserStats#GetPlayerAchievements)
* [GetSchemaForGame](https://github.com/almic/steam-js-api/wiki/ISteamUserStats#GetSchemaForGame)
* [GetUserStatsForGame](https://github.com/almic/steam-js-api/wiki/ISteamUserStats#GetUserStatsForGame)

#### IEconService
* [GetTradeHistory](https://github.com/almic/steam-js-api/wiki/IEconService#GetTradeHistory)
* [GetTradeStatus](https://github.com/almic/steam-js-api/wiki/IEconService#GetTradeStatus)

#### ISteamEconomy
* [GetAssetClassInfo](https://github.com/almic/steam-js-api/wiki/ISteamEconomy#GetAssetClassInfo)
* [GetAssetPrices](https://github.com/almic/steam-js-api/wiki/ISteamEconomy#GetAssetPrices)

#### Special
* [GetGroupInfo](https://github.com/almic/steam-js-api/wiki/Special#GetGroupInfo)

#### CSGO
* [GetGameMapsPlaytime](https://github.com/almic/steam-js-api/wiki/CSGO#GetGameMapsPlaytime)
* [GetGameServersStatus](https://github.com/almic/steam-js-api/wiki/CSGO#GetGameServersStatus)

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