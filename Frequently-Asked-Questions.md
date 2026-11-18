## How do Norilight and Norishine relate to Moonlight, Sunshine and Apollo?

Norilight is a client built on [Moonlight PC](https://github.com/moonlight-stream/moonlight-qt),
with additions that follow [Artemis](https://github.com/ClassicOldSong/moonlight-android).
Norishine is a host built on [Apollo](https://github.com/ClassicOldSong/Apollo), which comes
from [Sunshine](https://github.com/LizardByte/Sunshine). Both speak the same protocol, so they
work with the rest of that family.

## Do I need both?

No. Norilight streams from Norishine, Apollo, Vibepollo and Sunshine; Norishine streams to
Norilight, Moonlight, Artemis and other compatible clients. Some features need the pair:
[managing the host from Norilight](Norilight-Guide#managing-a-norishine-host), Norilight's
reports to the [adaptive bitrate](Norilight-Guide#adaptive-bitrate), and the host side of
[Tuning](Norilight-Guide#tuning).

## Which systems are supported?

Norishine: Windows 10 and 11. Norilight: Windows 10 and 11 (x64) and macOS. Linux builds of
both are planned. On Android, use [Artemis](https://github.com/ClassicOldSong/moonlight-android)
or Moonlight; an Android Norilight for handhelds is planned too.

## Is there a stable release?

Not yet. Both are released as nightly builds, which update themselves: Norilight checks at
each start, Norishine shows an **Update** button on its home page. See
[Updating Norilight](Norilight-Guide#updating) and [Updating Norishine](Norishine-Guide#updating).

## Can I keep Apollo or Vibepollo installed?

Yes: the installer's **Keep both** option leaves it in place and moves Norishine to port 48989.
See [Coming from Another Host](Coming-from-Another-Host).

## A device says "Permission denied" when I start an app

Devices paired after the first may only watch until you allow more. In Norishine's web UI,
open **Devices**, click the device and choose **Play** or **Full control**. See
[Devices and permissions](Norishine-Guide#devices-and-permissions).

## I forgot the web UI password

See [Forgot the password](Norishine-Guide#forgot-the-password).

## Why do my devices have to pair again?

After [resetting Norishine](Norishine-Guide#resetting-norishine), the host has a new identity
and no paired devices, so every client pairs again (remove the old entry in the client).
After [resetting Norilight](Norilight-Guide#resetting-norilight), Norilight is a new device to
every host.

## How do I stream my whole desktop?

Pick **Desktop** in the app list. See
[Streaming your entire desktop](Setup-Guide#streaming-your-entire-desktop).

## Can I stream outside my home?

Yes, with UPnP, a VPN such as Tailscale or ZeroTier, or port forwarding. See
[Streaming over the Internet](Setup-Guide#streaming-over-the-internet).

## Where are the logs?

See [Logs](Troubleshooting#logs).
