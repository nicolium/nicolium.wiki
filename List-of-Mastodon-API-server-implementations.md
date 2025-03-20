This table aims to provide a complete list of servers implementing (a subset or superset of) [Mastodon REST API](https://docs.joinmastodon.org/client/intro/).

## Criteria

The table lists projects implementing Mastodon client API, most importantly other ActivityPub implementations, aiming to support Mastodon client apps. This includes plugins for other software, like [Enable Mastodon Apps](https://wordpress.org/plugins/enable-mastodon-apps/) for WordPress, and forks of other MastoAPI servers, in case they provide notable changes to the API compared to upstream.

Software not including ActivityPub (e.g. an [ATProto client bridge](https://github.com/videah/SkyBridge)) can be added to the list, as long as they somehow align with the Fediverse philosophy. Forks of Mastodon developed for use by a centralized platform like Gab Social or Truth Social, while they provide a superset of (outdated) Mastodon API, do not belong here.

The goal of the list is to be useful for Mastodon client developers like me, who want to provide broad, tested support for alternative implementations.

## List

|Name|Language|Source code|API docs|
|-|-|-|-|
|[**Mastodon**](https://joinmastodon.org/)|Ruby|[GitHub](https://github.com/mastodon/mastodon)|[🔗](https://docs.joinmastodon.org/client/)|
|↳ [Fedibird](https://scrapbox.io/fedibird/)|Ruby|[GitHub](https://github.com/fedibird/mastodon/tree/fedibird)||
|↳ [glitch-soc](https://glitch-soc.github.io/docs)|Ruby|[GitHub](https://github.com/glitch-soc/mastodon/)||
|↳ ↳ [Chuckya](https://github.com/TheEssem/mastodon)|Ruby|[GitHub](https://github.com/TheEssem/mastodon/)||
|↳ [Hometown](https://github.com/hometown-fork/hometown)|Ruby|[GitHub](https://github.com/hometown-fork/hometown)||
|↳ [Kmyblue](https://github.com/kmycode/mastodon)|Ruby|[GitHub](https://github.com/kmycode/mastodon)|[🔗](https://github.com/kmycode/mastodon/wiki#kmyblue%E7%8B%AC%E8%87%AA%E5%AE%9F%E8%A3%85apifedibird%E4%BA%92%E6%8F%9B%E5%90%AB%E3%82%80)|
|[Ditto](https://soapbox.pub/ditto/)|TypeScript|[GitLab](https://gitlab.com/soapbox-pub/ditto)|[🔗](https://docs.soapbox.pub/ditto/api)|
|[Emissary](https://emissary.dev/)|Go|[GitHub](https://github.com/EmissarySocial/emissary)|[🔗](https://github.com/EmissarySocial/emissary/blob/main/FEDERATION.md#mastodon-api)|
|[Enable Mastodon Apps](https://wordpress.org/plugins/enable-mastodon-apps/) for WordPress|PHP|[GitHub](https://github.com/akirk/enable-mastodon-apps)|[🔗](https://github.com/akirk/enable-mastodon-apps?tab=readme-ov-file#mastodon-api-implementation)|
|[Firefish](https://codeberg.org/firefish/firefish)|TypeScript|[Codeberg](https://codeberg.org/firefish/firefish)||
|↳ [Iceshrimp](https://iceshrimp.dev/)|TypeScript|[Forgejo (self-hosted)](https://iceshrimp.dev/iceshrimp/iceshrimp)||
|[Friendica](https://friendi.ca/)|PHP|[GitHub](https://github.com/friendica/friendica)|[🔗](https://github.com/friendica/friendica/blob/develop/doc/API-Mastodon.md)|
|[GoToSocial](https://gotosocial.org/)|Go|[GitHub](https://github.com/superseriousbusiness/gotosocial)|[🔗](https://docs.gotosocial.org/en/latest/api/swagger/)|
|[Hollo](https://docs.hollo.social/)|TypeScript|[GitHub](https://github.com/dahlia/hollo)||
|[Iceshrimp.NET](https://iceshrimp.net/)|C#|[Forgejo (self-hosted)](https://iceshrimp.dev/iceshrimp/iceshrimp.net)||
|[Mitra](https://codeberg.org/silverpill/mitra)|Rust|[Codeberg](https://codeberg.org/silverpill/mitra)|[🔗](https://codeberg.org/silverpill/mitra/src/branch/main/docs/openapi.yaml)|
|[Nextcloud Social](https://apps.nextcloud.com/apps/social)|PHP|[GitHub](https://github.com/nextcloud/social)|[🔗](https://github.com/nextcloud/social/blob/master/docs/Testing-the-API.md)|
|[Pixelfed](https://pixelfed.org/)|PHP|[GitHub](https://github.com/pixelfed/pixelfed)||
|[Pleroma](https://pleroma.social/)|Elixir|[GitLab (self-hosted)](https://git.pleroma.social/pleroma/pleroma)|[🔗](https://docs.pleroma.social/backend/development/API/differences_in_mastoapi_responses/) [🔗](https://docs.pleroma.social/backend/development/API/pleroma_api/)|
|↳ [Akkoma](https://akkoma.social/)|Elixir|[Forgejo (self-hosted)](https://akkoma.dev/AkkomaGang/akkoma)|[🔗](https://docs.akkoma.dev/stable/development/API/differences_in_mastoapi_responses/) [🔗](https://docs.akkoma.dev/stable/development/API/akkoma_api/)|
|↳ [pl](https://github.com/mkljczk/pl)|Elixir|[GitHub](https://github.com/mkljczk/pl)|[🔗](https://github.com/mkljczk/pl/blob/fork/docs/development/API/differences_in_mastoapi_responses.md) [🔗](https://github.com/mkljczk/pl/blob/fork/docs/development/API/pleroma_api.md)|
|↳ [Rebased](https://soapbox.pub/)|Elixir|[GitLab](https://gitlab.com/soapbox-pub/rebased/)||
|[Sharkey](https://docs.joinsharkey.org)|TypeScript|[GitLab (self-hosted)](https://activitypub.software/TransFem-org/Sharkey)||
|[SkyBridge](https://github.com/videah/SkyBridge)|Dart|[GitHub](https://github.com/videah/SkyBridge)||
|[snac2](https://codeberg.org/grunfink/snac2)|C|[Codeberg](https://codeberg.org/grunfink/snac2)||
|[Takahē](https://jointakahe.org/)|Python|[GitHub](https://github.com/jointakahe/takahe)||
|[Toki](https://github.com/purifetchi/Toki)|C#|[GitHub](https://github.com/purifetchi/Toki)||
|[Wildebeest](https://github.com/cloudflare/wildebeest)|TypeScript|[GitHub](https://github.com/cloudflare/wildebeest)||