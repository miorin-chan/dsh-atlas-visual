# Visual Modular Improvement Plan

[中文](README.zh.md)

Visual Atlas brings seven appearance and sidebar plugins together in one DeepSeek Harness **Plugins** card,
each with its own switch.
Two members sit together on the card: Peak clock, a 12-hour timeline by default
with an optional compact text countdown, and Hide signed-in card.
Aggressive sidebar and Peak clock are enabled by default.
The other members are opt-in, and member settings appear on the bundle page.

To use the local checkout, prepare it as described in the [maintenance guide](docs/README.md),
then select its directory in **Plugins** → **Add plugin**.
The published npm version does not include the local Peak clock member.
Publish it and replace the `link:` spec before the next Atlas release.
If a member is already enabled on its own, including the retired Peak pricing timeline,
disable the duplicate before enabling this bundle.
