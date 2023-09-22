# Akuvox SmartPlus Door Intercom Integration for Home Assistant

![Akuvox SmartPlus](akuvox_logo.png)


Integrate your Akuvox SmartPlus mobile app with Home Assistant. With this integration, you can access you door camera feeds, trigger door relays to open doors, and view your temporary keys _(support for adding temporary keys comming soon)_.

## Features

- **Door Camera Feeds:** Access live camera feeds from your Akuvox SmartPlus Door Intercom.
- **Relay Button Control:** Open doors remotely using Home Assistant.
- **Temporary Keys:** View and manage temporary access keys.
- **Token Management:** Easily modify your account tokens via Home Assistant.

## Installation

The easiest way to install Akuvox is though [HACS (the Home Assistant Community Store)](https://hacs.xyz/)

### Via HACS (Recommended)

1. If you don't have HACS installed yet, follow the [official installation guide](https://hacs.xyz/docs/installation/manual).

1. Add the Akuvox SmartPlus repository to HACS by clicking here:
<a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=nimroddolev&repository=akuvox&category=integration" title="Akuvox HACS repository" target="_blank"><img loading="lazy" src="https://my.home-assistant.io/badges/hacs_repository.svg"></a>

1. Click `ADD`: <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nimroddolev/akuvox/main/images/wiki/installation/add_custom_repository-dark.png"><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/nimroddolev/akuvox/main/images/wiki/installation/add_custom_repository-light.png"><img src="https://raw.githubusercontent.com/nimroddolev/akuvox/main/images/wiki/installation/add_custom_repository-dark.png">

1. Restart Home Assistant.

Or:

### Manual Installation

1. Using your file browser of choice open the directory for your HA configuration (where you find configuration.yaml).
2. Create a ```custom_components``` directory if it does not already exist.
3. Add a subdirectory inside ```custom_components``` named ```akuvox```.
4. Download all the files from the ```custom_components/akuvox/``` directory in this repository.
5. Place them into the new ```custom_components/akuvox``` directory you created.
6. Restart Home Assistant.

## 2. Add the Akuvox Integration

1. Click this button:
<a href="https://my.home-assistant.io/redirect/config_flow_start/?domain=akuvox" rel="nofollow"><img src="https://camo.githubusercontent.com/637fd24a458765d763a6dced4b312c503f54397bdd9b683584ef8054f305cd7f/68747470733a2f2f6d792e686f6d652d617373697374616e742e696f2f6261646765732f636f6e6669675f666c6f775f73746172742e737667" alt="Open your Home Assistant instance and start setting up a new integration." data-canonical-src="https://my.home-assistant.io/badges/config_flow_start.svg" style="max-width: 100%;"></a> to add the integration.

1. Click `OPEN LINK`

1. Select a sign in method

### Method 1: SMS Verification (Recommended)

Sigining in via SMS verification will sign you out from the SmartPlus app on your device. If you wish to stay signed in on the app and also use the integration in Home Assistant please use the `App Tokens` sign in method, below.

1. Select `Continue sign-in with SMS Verification` and click `NEXT`

1. Enter your phone number and click `NEXT` to receive your SMS verification code

1. Enter your code and click `NEXT`

### Method 2: App Tokens (Advanced)

To obtain your tokens you can use an HTTP proxy [such as mitmproxy](https://mitmproxy.org/)

1. Connect your device to your HTTP proxy

1. Log out from your SmartPlus app, and then log in with your phone number and SMS code

1. Search for `akuvox`, and you should see the `servers_list` request. Click on it and in the `Requests` tab you should find your `auth_token` anf `token` values

1. Enter your phone number, your `auth_token` and your `token` values and click `NEXT`

### You should now have one device per Akuvox door camera

Once configured, Akuvox cameras & door buttons will appear as a device with a camera entity and a button entity, whcih when pressed triggers the door relay and opens the doors directly from Home Assistant.
