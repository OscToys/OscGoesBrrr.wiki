## Need help? Join the OscGoesBrrr Discord at https://osc.toys/discord

## 1. Add VRCFury to your project

* Download VRCFury from https://vrcfury.com/download
* Drag the unitypackage into your project
* If you already had VRCFury installed before, click `Tools > VRCFury > Update VRCFury`

## 2. Run the VRCFury Haptic Upgrader
* Click the main object for your avatar in the hierarchy on the left

![image](https://user-images.githubusercontent.com/117542830/228536777-a3416c39-9fd6-433b-9e30-a4c4fee1e907.png)

* At the top of the window, click `Tools > VRCFury > Haptics > Upgrade Legacy Haptics`

![image](https://user-images.githubusercontent.com/117542830/228536815-96918719-964c-478d-ae1d-3e72bc7573ab.png)

* A window should notify you of which objects will be upgraded. Be sure all your haptic zones are listed, then click OK! When your avatar is selected, you should see a red capsule enveloping your penetrators, and green spheres/arrows indicating your orifices. If you want to add new orifices, or your penetrators are not automatically detected, you can follow the sections down below to add them manually.

> Note: If your avatar was previously setup using Fluff's Toolbox DPS Setup or Universal DPS Attachment System, your menu toggles may move into a new folder named `Sockets`.

## 3. Upload

* Upload your avatar and you're done!

> Trying to link toys to your avatar? Now that your avatar is updated, go back to [How to use OscGoesBrrr](https://osc.toys)

## **No orifices yet? No Problem!**

* You don't need DPS or TPS to have a fully-featured orifice! OGB orifices are **fully** DPS and TPS compatible, and come with their own menu toggles by default! **There's no reason to use DPS or TPS orifices ever again.**
* Click `Tools > VRCFury > Haptics > Create Haptic Socket`
* Move the created object onto the appropriate bone, then rotate it into position
* Don't forget, you'll need to turn the hole on or off in your in-game menu! All added holes will be automatically available in the "Holes" expression menu. To customize the name of the orifice in the menu, set the `Name` field in the Orifice component on the new object you created.

## Note for prefab artists

If you distribute penetrator prefabs, orifice prefabs, or avatar bases containing either, I'd recommend running this upgrade tool and then distributing VRCFury along with your prefab.

However, if you would prefer your prefab to be standalone without a VRCFury dependency, you can select the penetrator or orifice component, then go to `Tools > VRCFury > Haptics > Bake Haptic Component`. This will convert the component into vrchat senders immediately.

BEWARE! By baking the components, the avatar will only be capable of triggering OTHER'S toys. For the avatar owner's toys to work, they will need to run the VRCFury upgrade tool on the avatar again to convert the baked colliders back into components.

## How to add a penetrator without DPS or TPS

* Note that without DPS or TPS, your penetrator will not "deform into" orifices, OGB will only make toy support work.
* Add a `VRCFury Haptic Plug` component to the object with the penetrator's mesh component. The length and radius should be detected automatically.
* If you don't have a separate penetrator mesh, or the calculated dimensions don't look right, add the component to an empty attached to the proper bone instead, then uncheck `Detect length / radius from mesh` and specify them manually. You can move / rotate the empty into position.

## Why doesn't OGB re-use lights using parent constraints?

When setting up raliv orifices by hand, using parent constraints to move a single orifice around may be helpful to ensure only one orifice is enabled at a time (enabling more that one can cause some very unusual issues!).

So why don't OGB orifices use this trick?

* Deactivated lights have no impact on render performance, meaning it's not bad to have extra lights that are off.
* A single orifice uses 2 lights, which already marks your vrchat avatar as "Very Poor." Additional lights won't make your performance rank any worse.
* Parent constraints are very slightly less performant than placing objects directly on their parent bone.
* If sharing one orifice to multiple locations, OGB is unable to detect which specific orifice is penetrated since they all share the same parameter name.
* When orifice light and contact installation is automated by VRCFury, it already ensures only one can be activate at a time by using parameter drivers.
* Constraints introduce massive amounts of jitter to contacts due to a vrchat bug. This causes unexpected variations in depth animations and haptics.

To put it simply: Re-using lights is actually less feature-rich and slightly less performant.