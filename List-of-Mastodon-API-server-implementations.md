This table aims to provide a complete list of projects implementing (a subset or a superset of) [Mastodon REST API](https://docs.joinmastodon.org/client/intro/).

## Criteria

The table lists projects implementing Mastodon client API, most importantly other ActivityPub implementations, which aim to support Mastodon client apps. This includes plugins for other software, like [Enable Mastodon Apps](https://wordpress.org/plugins/enable-mastodon-apps/) for WordPress, and forks of other MastoAPI servers, in case they provide notable changes to the API compared to upstream.

Software not including ActivityPub (e.g. an [ATProto client bridge](https://github.com/videah/SkyBridge)) can be added, as long as they somehow align with the Fediverse philosophy. Forks of Mastodon developed for a centralized platform like Gab Social or Truth Social, while providing a superset of (outdated) Mastodon API, do not belong here.

The goal of the list is to provide a useful tool for Mastodon client developers like me, who want to provide broad, tested support for alternative implementations.

|Name|Language|Source code|API docs|
|-|-|-|-|
|[**Mastodon**](https://joinmastodon.org/)|Ruby|[GitHub](https://github.com/mastodon/mastodon)|[🔗](https://docs.joinmastodon.org/client/)|
|↳ [Kmyblue](https://github.com/kmycode/mastodon)|Ruby|[GitHub](https://github.com/kmycode/mastodon)|[🔗](https://github.com/kmycode/mastodon/wiki#kmyblue%E7%8B%AC%E8%87%AA%E5%AE%9F%E8%A3%85apifedibird%E4%BA%92%E6%8F%9B%E5%90%AB%E3%82%80)|
|[Ditto](https://soapbox.pub/ditto/)|TypeScript|[GitLab](https://gitlab.com/soapbox-pub/ditto)|[🔗](https://docs.soapbox.pub/ditto/api)|
|[Firefish](https://codeberg.org/firefish/firefish)|TypeScript|[Codeberg](https://codeberg.org/firefish/firefish)||
|[Friendica](https://friendi.ca/)|PHP|[GitHub](https://github.com/friendica/friendica)|[🔗](https://github.com/friendica/friendica/blob/develop/doc/API-Mastodon.md)|
|[GoToSocial](https://gotosocial.org/)|Go|[GitHub](https://github.com/superseriousbusiness/gotosocial)|[🔗](https://docs.gotosocial.org/en/latest/api/swagger/)|
|[Iceshrimp](https://iceshrimp.dev/)|TypeScript|[Forgejo (self-hosted)](https://iceshrimp.dev/iceshrimp/iceshrimp)||
|[Iceshrimp.NET](https://iceshrimp.net/)|C#|[Forgejo (self-hosted)](https://iceshrimp.dev/iceshrimp/iceshrimp.net)||