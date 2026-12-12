# <img height="35" src="/LocalDevVPN/Assets.xcassets/AppIcon.appiconset/image-5.png" alt="Logo"> LocalDevVPN

**Unofficial personal fork for iPhone Duo.** Based on [LocalDevVPN by jkcoxson and contributors](https://github.com/jkcoxson/LocalDevVPN), originally [StosVPN by the SideStore Team](https://github.com/SideStore/StosVPN). See [LICENSE](LICENSE).

The dashboard fits the available width, supports landscape, and keeps setup instructions scrollable. The VPN and packet tunnel use the original code.

## Build and download on iPhone

1. Sign in to GitHub in Safari and open [Actions](https://github.com/renegades43/LocalDevVPN/actions). If GitHub asks you to enable workflows for this fork, review the [build steps](.github/workflows/build.yml) first.
2. Open [Build IPA with Fake Signing](https://github.com/renegades43/LocalDevVPN/actions/workflows/build.yml). Select the latest successful run on `main`. If none is listed, choose **Run workflow** on `main` and wait for the green check.
3. Under **Artifacts**, download **LocalDevVPN-IPA.ipa**. In Files, extract the outer ZIP once to get `LocalDevVPN-fakesigned.ipa`.
4. Sign that IPA locally in Feather, keeping the TunnelProv extension. The app requires Personal VPN and a packet tunnel provider, and the extension needs packet tunnel permission. Keep your certificate and provisioning files on your device.

The build compiles the app from this fork using Xcode. The placeholder signature preserves entitlement requests for local signing. A successful build alone cannot confirm that your provisioning profile supports those requests.

## Download
Sadly, Apple has removed LocalDevVPN from the App Store.

If you downloaded it before, you can still redownload the last App Store version from your purchases. Otherwise you have to build or sideload it yourself, which needs the VPN entitlement, so a paid Apple Developer account.

## About
LocalDevVPN is a developer tool for creating and managing local network tunnels directly on iOS. It gives you a secure, isolated virtual interface for testing and debugging without sending traffic to external servers.

Key Features:
  - Local network tunneling: spin up a dedicated virtual interface for development and testing
  - Custom network configuration: set device IP, tunnel IP, and subnet mask
  - One-touch connection: quick connect/disconnect with clear status
  - Auto-connect: optionally start the tunnel when the app launches
  - Connection monitoring: track connection time and live status
  - Comprehensive logging: review detailed connection logs for troubleshooting

  Ideal for developers, network engineers, and testers who need precise control over a local network environment. All traffic stays on-device with no data collection or external
  connections. 
  
  Requires iOS 15.0 or later.
