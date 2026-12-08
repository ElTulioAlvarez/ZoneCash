# Zone//Cash | Physical Currency & Wallet Restoration

**AntimatterMX · Primate Engineering Division**

Restore the native wallet in S.T.A.L.K.E.R. Anomaly and turn your spendable rubles into physical cash. Keep your savings in a stash and carry only what you need for your next expedition.

![Unified wallet with affordable withdrawal options](docs/screenshots/05-unified-affordable-options.png)

## Download

Download `ZoneCash-v0.1.0-rc.1.zip` from [GitHub Releases](https://github.com/ElTulioAlvarez/ZoneCash/releases). Install the ZIP directly in Mod Organizer 2 (MO2). The archive contains `gamedata` at its root.

## Features

- Restores native wallet withdrawal actions: 100, 500, 1,000 and 5,000 RU.
- Adds five physical cash denominations: 10,000, 50,000, 100,000, 500,000 and 1,000,000 RU.
- Store cash in stashes and recover it to your spendable balance.
- Withdrawal options are filtered by available funds.
- Reuses native money handling, sound effects, models and icons.
- No original game scripts or executables overwritten; no MCM or GAMMA-specific assets required by this code.

Extended items currently reuse the native 5,000 RU icon/model, with distinct item names, amounts and weights. The new item descriptions are English.

## Requirements and compatibility

S.T.A.L.K.E.R. Anomaly 1.5.3 and a modified engine supporting both DLTX and Lua Unlocalizer, such as [Demonized Modded Exes](https://github.com/themrdemonized/xray-monolith/releases).

| Environment | Status |
|---|---|
| GAMMA 0.9.5 RC3 + neXt-Ray | Unified build tested by developer |
| Standalone Anomaly 1.5.3 + compatible Modded Exes | Expected to work; not yet tested |
| Anomaly 1.5.3 with original unmodified executables | Unsupported |
| Other modpacks | Not tested |

GAMMA itself is not an identified dependency. Compatible engine extensions are required. Do not replace your modpack's executables just to install this addon.

## Installation

1. Close the game and back up your save.
2. Install the release ZIP using MO2's **Install a new mod from an archive** option.
3. Enable Zone//Cash. If using the two earlier test modules, disable both and enable only the unified addon. Custom item section IDs are unchanged.
4. Launch the game with your compatible executable and use a separate test save first.
5. Right-click the wallet, choose a withdrawal amount, and move the cash into a stash. Take it back to restore your spendable balance.

## Test evidence

The unified package was tested on GAMMA 0.9.5 RC3 with neXt-Ray on December 8, 2026. At 2,223 RU, only 100, 500 and 1,000 RU withdrawals appeared; at 23 RU no withdrawal options remained. Mixed native and extended denominations were stored and recovered, restoring the starting total of 3,057,223 RU. Earlier separate-module tests included a full game/MO2 restart with ten native 5,000 RU bills in a stash and a three-million-RU withdrawal and recovery.

| Cash in stash during unified test | Total |
|---|---:|
| 3 x 1,000,000 RU | 3,000,000 RU |
| 11 x 5,000 RU | 55,000 RU |
| 2 x 1,000 RU | 2,000 RU |
| 2 x 100 RU | 200 RU |
| Remaining spendable balance | 23 RU |
| **Total** | **3,057,223 RU** |

![No available withdrawals at 23 RU](docs/screenshots/06-unified-insufficient-funds.png)

![Mixed denominations in a stash](docs/screenshots/07-unified-stash.png)

![Full balance recovered](docs/screenshots/08-unified-full-recovery.png)

See [all test screenshots](docs/screenshots/README.md), including the earlier prototypes. Standalone Anomaly, persistence of extended items across a full restart, and the remaining denominations individually are not fully validated; this is a release candidate.

## Uninstallation

Recover **all** custom cash objects, including those in remote stashes or on the ground, verify your balance, save, and only then disable the addon. Alternatively restore a pre-install save. Removing a mod while its custom objects exist in a saved game may break that save. If an unconfirmed spawn is logged, do not retry or save until checking the balance and inventory.

## Feedback

Please report your engine, game/modpack version, reproduction steps and relevant log excerpts through [GitHub Issues](https://github.com/ElTulioAlvarez/ZoneCash/issues). Constructive feedback is welcome. Keep discussions respectful regardless of which modpack you play.

## Support the project

Zone//Cash is free to download and use. If you enjoy the addon and would like to support my work, you can make an optional donation via PayPal. Every contribution is appreciated, but donations are never required.

**[Donate via PayPal](https://www.paypal.com/donate/?hosted_button_id=6W4QGBMWBASKU)**

<a href="https://www.paypal.com/donate/?hosted_button_id=6W4QGBMWBASKU"><img src="docs/paypal-donate-qr.png" alt="Scan to donate via PayPal" width="220"></a>

Thank you for every download, comment, bug report and contribution. Much love and a big thank you from Mexico!

## Credits

The Anomaly team for the original money system; MerelyMezz and TheMrDemonized for DLTX and the modified engine features. Zone//Cash uses existing game assets and does not redistribute them or engine binaries.

## License

No distribution license for the new addon code has been selected yet. Public source visibility does not itself grant redistribution rights. Existing game assets and engine features remain subject to their respective terms.

Much love from Mexico. Good hunting, stalkers!
