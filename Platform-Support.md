The fediverse is very diverse software-wise, there are multiple backends that communicate with each other using ActivityPub. The client situation is a bit different. Since Mastodon is the most popular backend, it also has the most apps written for it and its API. Many of the other backends, wanting to take advantage of it, also implement the Mastodon API so that their users can use the same apps made for Mastodon. However, they sometimes have unique features, such as emoji reactions or quote posts, and **extend** the API so that clients who want to implement them can.

Tuba tries to implement as many of the extensions as possible while not breaking the latest vanilla Mastodon experience.

What we are trying to avoid:
- Toggling extensions based on nodeinfo - not only is it unreliable, but it'd require an update every time a new backend comes out, instead, try to figure out what features are supported (for example, if the API returns a "quote id" then it's safe to assume it supports quotes)
- Disabling features based on backend or backend version - our base feature set will always be on par with the latest Mastodon version, if your backend is outdated or doesn't support certain features (like hashtag following), those features won't work for you (unless it's easy to detect as mentioned previously)

# Tiers

| Tier 1 | Tier 2 | Tier 3 | Tier 4 |
| --- | --- | --- | --- |
| Tuba is usually tested on these platforms before a release. <br> Feature requests and bugs reports are prioritized. | Tuba is not tested on these platforms. <br> Feature requests and bug reports are prioritized. | Tuba does not support these platforms fully. <br> Feature requests and bug reports are best effort. | Tuba does not support these platforms. <br> Feature requests and bug reports are to be considered on case by case. |
| <img src="https://github.com/GeopJr/Tuba/assets/18014039/4361cd9b-f931-4361-8a47-b049fede8347" alt="" width="16px" /> **Mastodon** | <img src="https://github.com/GeopJr/Tuba/assets/18014039/a5c2902c-3777-4f43-9748-0958cc9f5aee" alt="" height="16px" /> **Pleroma** | <img src="https://github.com/GeopJr/Tuba/assets/18014039/a33fa5e3-63f8-4bde-bf85-1b6a6c4c2d37" alt="" width="16px" /> **Firefish** | **Smilodon** |
| <img src="https://github.com/GeopJr/Tuba/assets/18014039/99fcdaa9-3256-473c-b4e8-e4dee483b019" alt="" width="16px" /> **Glitch-soc** | <img src="https://github.com/GeopJr/Tuba/assets/18014039/804ba0b9-8dc6-4582-85e2-aa6f611d242b" alt="" width="16px" /> **Takahē** | <img src="https://github.com/GeopJr/Tuba/assets/18014039/cbc1e471-164c-4d25-867f-209f35e78ad3" alt="" width="16px" /> **Iceshrimp** | <img src="https://github.com/GeopJr/Tuba/assets/18014039/0bf61e5e-27fd-4e7e-90a8-b7530853d689" alt="" width="16px" /> **Misskey** <br> (No MastoAPI) |
| <img src="https://github.com/GeopJr/Tuba/assets/18014039/33704a50-5304-40d5-be39-92884cceb93f" alt="" width="16px" /> **GoToSocial** | **Hometown** | **Sharkey** | <img src="https://github.com/GeopJr/Tuba/assets/18014039/4644327e-4aa9-4989-a8dd-9914bc5e8e9c" alt="" width="16px" /> **BookWyrm** <br> (API used in preview cards) |
| <img src="https://github.com/GeopJr/Tuba/assets/18014039/39070fc5-d110-44bf-b773-eb5e552438ad" alt="" width="16px" /> **Akkoma** | | <img src="https://github.com/GeopJr/Tuba/assets/18014039/a613fd3c-0e8f-4251-b028-2b7b99693a32" alt="" width="16px" /> **friendica** | <img src="https://github.com/GeopJr/Tuba/assets/18014039/82fb0012-6762-458c-8c8b-236601ed9cf8" alt="" width="16px" /> **Funkwhale** <br> (API used in preview cards) |
| | | **Pixelfed** | <img src="https://github.com/GeopJr/Tuba/assets/18014039/068acb58-1cc1-41e1-998d-0cc2b5ef0e8d" alt="" height="16px" /> **Peertube** <br> (API to be used in preview cards) |
| | | | **snac2** |
| | | | <img src="https://github.com/GeopJr/Tuba/assets/18014039/41405c13-426e-43ef-a624-569882ff8c87" alt="" height="16px" /> **Bonfire** |

Items in Tier 4 are either completely dismissed (Smilodon), completely done (for our needs at least) (BookWyrm, Funkwhale, Peertube) or there's willingness to bump their tier eventually (Misskey, snac2, Bonfire)