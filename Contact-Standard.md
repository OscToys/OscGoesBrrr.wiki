OscGoesBrrr depends on contact senders to be created using the VRCFury haptics standard, which is an expansion of the Poiyomi TPS Contact Standard. Usually, users do not need to know this information, as it is built into the VRCFury haptics upgrade tool.

## Penetrators

* Contact Sender
  * Center on penetrator root
  * Radius = Length of penetrator (should extend to the penetrator tip)
  * Collision Tag = `TPS_Pen_Penetrating`
* Contact Sender
  * Center on penetrator root
  * Radius = 0.01 units
  * Collision Tag = `TPS_Pen_Root`
  * This sender helps an orifice understand how penetrated it is
* Contact Sender
  * Center on penetrator root
  * Radius = Length of penetrator - Average width of penetrator
  * Collision Tag = `TPS_Pen_Width`
  * This sender assists TPS in animating orifice penetration properly based on penetrator width
* Contact Sender
  * Capsule contact, as well shaped around the dick as possible
  * Collision Tag = `TPS_Pen_Close`
  * This sender assists OGB in supporting frottage between two penetrators

## Orifices

* Contact Sender
  * Center on primary penetration light, at entrance to orifice
  * Radius = 0.01 units
  * Collision Tag = `TPS_Orf_Root`
* Contact Sender
  * (Optional) This sender assists TPS in preventing penetration into the rear of an orifice.
  * Center 0.01 units outside of orifice from main sender
  * Radius = 0.01 units
  * Collision Tag = `TPS_Orf_Norm`

## About Receivers

Receiver specifics are primarily implementation-specific. Poiyomi TPS creates receivers to assist in curving and animation interactions. VRCFury Haptics creates its own receivers specifically for haptic interactions. The only important part is that receivers should take advantage of the collision tags used by the senders above to remain compatible.