## Need help? Join the OscGoesBrrr Discord at https://osc.toys/discord

## 1. Upgrade your avatars with OGB support

* Follow the instructions at [Avatar Setup](https://osc.toys/avatar)
* **Your partners will also need to upgrade in order to trigger your parts.** (Same instructions for them)
  * If your partners do not upgrade their avatar using the OGB tool, your parts can still interact with their hands, feet, head, or (to a lesser extent) penetrators configured with Poiyomi TPS 8.1.
* Don't have an avatar to test with yet? Here's a public avatar upgraded with OGB, with a SFW penetrator in one hand and SFW orifice in the other: https://vrchat.com/home/world/wrld_1b6c8376-b854-44c9-9cd2-0f12528e4c09

## 2. Run OscGoesBrrr

* Install and run OGB from https://osc.toys/download

> Running mac or linux? OGB hasn't been tested on them, but you can probably clone the repo, make sure nodejs is installed, then `npm install && npm run build && npm start`

## 3. Run Intiface

**A. Either use a blutooth dongle on your computer:**

> The official Lovense Dongle is **not recommended**. It works, but often has lag issues, especially when using with more than one toy, or toys with more than one motor.

> Bluetooth built into your computer may work, but will likely have poor signal. Dongles are often better, as you can use a USB extension to move them closer to yourself.

* Download the latest version of Intiface Central from https://intiface.com/central/
* Launch it and click the big play button

**B. OR use your phone:**

> Note: Intiface Mobile only works when the app is in the foreground right now. This means you'll have to keep your phone screen on, and the app focused. This is an issue being worked on by the Intiface developers.

* Download Intiface Central for [Android](https://play.google.com/store/apps/details?id=com.nonpolynomial.intiface_central) or [IOS](https://apps.apple.com/us/app/intiface-central/id6444728067)
* If using android, enable "Use App Foregrounding" in the Intiface app options, which will allow it to keep working with the screen off
* Make sure your phone is on the same wifi as your computer
* Run the app, and take note of the `Server IP`
* In OGB's Advanced Settings box, put `bio.port=192.168.1.199:12345` (replace the IP address with the server IP shown in the app)

## 4. Enable OSC
* In VRChat, in the radial hand menu, ensue that Options -> OSC -> Enabled is on.

## 5. You’re done!

When your contacts are active, and are collided with by contacts of the other type, OscGoesBrrr should show an increase in levels, and your toy should activate. If you need help, check out the discord at the top! For advanced configuration (binding certain toys to certain objects, adjusting intensity, etc) check out [this page](https://osc.toys/advanced).
