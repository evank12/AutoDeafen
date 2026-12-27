# ekfun AutoDeafen

Automatically deafens your Discord desktop client when you reach a configured percentage in a Geometry Dash level, then undeafens when you win or die.

The mod is maintained and ported by **ekfun** for Geode 6 and Geometry Dash 2.2091. It is based on the original AutoDeafen implementation by [tiny-nny](https://github.com/tiny-nny/AutoDeafen), whose original work is credited here.

## Features

- Configurable deafen percentage per level
- Global default enablement and percentage
- Automatic undeafen after a win, death, or level exit
- Optional local saving of the Discord application client ID and client secret
- Windows desktop Discord RPC support
- Android and iOS build targets

## Platform support

The Android and iOS builds make the Geode mod load on mobile, but Discord's mobile app does not expose the local RPC voice-control interface that this mod uses on desktop. As a result, automatic deafen of a call running in Discord Mobile is not currently supported. The mobile build displays this limitation instead of reporting a false successful deafen.

## Credential storage

The **Save Discord Credentials** setting is off by default. Turn it on before pasting your application credentials to keep them in the local Geode mod data. Turn it off to clear the stored client ID and client secret. The values are stored locally without encryption, so only enable this on a device account you control.

## Setup

On Windows, configure a Discord application and grant the mod the required RPC voice-write authorization. Open the pause-menu AutoDeafen button and follow the setup flow.

For troubleshooting and source, visit [the ekfun AutoDeafen repository](https://github.com/evank12/AutoDeafen).
