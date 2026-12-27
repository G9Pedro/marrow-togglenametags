# Toggle Nametags (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Toggle Nametags in the game](./docs/cover.webp)

![before](./docs/before.webp)

![self before](./docs/self_before.webp)

![self tag](./docs/self_tag.webp)

![shown again](./docs/shown_again.webp)
<!-- /pictures -->

Keys to hide name tags and boss bars, and to show your own name tag. For Minecraft `26.4.1`
with [Marrow](https://marrowmc.com), written in Blood. Client only: it works on any server.

> **Unofficial port:** This project is an independent, unofficial Marrow port of
> [Greek/ToggleNametags](https://github.com/Greek/ToggleNametags) (commit `10b96c4`,
> CC0-1.0). It is not made by, endorsed by, or affiliated with the upstream author or Mojang
> Studios. It was written new in Blood after the behaviour of the upstream mod.

## Keys

| Key | What |
|---|---|
| `-` | Hide or show all name tags |
| `M` | Hide or show boss bars |
| `]` | Show or hide your own name tag (third person) |

The keys are in Minecraft's key settings under "Toggle Nametags". The same three choices are
behind the mod's config button, and they are kept after a restart.

The config button also has "Nametag Opacity" and "Show nametag text shadow". Opacity 1 is the
default and keeps your own Text Background setting; lower values scale the original's 0.25
background down to nothing.

Marrow hides at most 256 name tags at once: in a bigger crowd the nearest ones are hidden.

## Better than the original

- **The chat messages can be translated.** The original writes them in English into the code.

## Install

In the Marrow launcher, or `marrow add togglenametags`.

## Status

Tested with the Marrow test host and a short fuzz run. Its in-game test, [`tests/e2e/togglenametags.json`](./tests/e2e/togglenametags.json), passes in the real Minecraft 26.4.1.

## License

Port code: MIT ([`LICENSE`](./LICENSE)). Upstream texts: CC0-1.0
([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM), [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).
