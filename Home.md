This is the documentation for Amniotic. It covers installation and usage. For a general overview (including why
anyone might want Amniotic in the first place) see [the project readme](https://link.frontmatter.ai/amniotic/readme).

# Installing

The simplest way to install is as a Home Assistant Addon. To do that, click here:

[![Open your Home Assistant instance and show the add add-on repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://link.frontmatter.ai/amniotic/addon-install)

For all other ways to install, see the [the Installing Manually section](Installing%20Manually).

# Usage

Once installed (and properly configured, if not running as an Addon), Amniotic will connect to Home Assistant via MQTT
and announce itself as a new device. You'll then see it in the Devices section of the
frontend:

[![Open your Home Assistant instance and show your devices.](https://my.home-assistant.io/badges/devices.svg)](https://my.home-assistant.io/redirect/devices/)

The device will have controls like these:

<figure><img src="assets/ha-controls.png" width="280"/></figure>

Since these controls and sensors are exposed as Home Assistant entities, you can also define and play custom mixes from
scenes, scripts, automations, etc. - and anything else Home Assistant will allow.

## Themes

With Amniotic ready to use, you will want to add some Themes. **See [the Themes section](Themes) for more**.

## Addon Configuration

This is entirely optional, but if you're running as a Home Assistant Addon, click here to load the Addon dashboard:

[![Open your Home Assistant instance and show the dashboard of a Supervisor add-on.](https://my.home-assistant.io/badges/supervisor_addon.svg)](https://my.home-assistant.io/redirect/supervisor_addon/?addon=da51adea_amniotic&repository_url=https%3A%2F%2Fgithub.com%2Ffmtr%2Famniotic)

In the Configuration tab, you can set where the Theme directory, audio devices, etc. (Non-addon configuration is covered
in the [Installing Manually](Installing%20Manually) section.)



