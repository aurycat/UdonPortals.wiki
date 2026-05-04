# Public fields and properties of PortalBehaviour

All fields/properties can be changed at any time, even while the portal is active, unless otherwise noted.

## `operatingMode` (`PortalBehaviourMode`) (field)

* **VisualsAndPhysics**
  * Default behavior. You can look through and walk through the portal.
* **VisualsOnly**
  * You can look through the portal, but it does not do any physics/teleporting to players or objects that pass through it. Use this if your portal is only for looks and cannot be passed through (e.g. a window).
* **PhysicsOnly**
  * The portal has the same teleporting behavior but does not show any image or render anything or even create a camera. If all you want is the physics/teleporting effect of the portal but not the visuals, use this to save performance by not calculating camera stuff.

The PortalBehaviour component must be disabled and reenabled for changes to this field to take effect at runtime.

## `partner` ([`Transform`](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Transform.html)) (field)

The Transform of the partner portal. Normally this is set to another PortalBehaviour object, but it could be anything. The "partner" doesn't actually have to be a working portal, it's just an arbitrary position in the world.

This field can be changed at any time. Do not set this field to null.

## `layerMask` ([`LayerMask`](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/LayerMask.html)) (property)

_(Use `"_layerMask"` if accessing via the Get/SetProgramVariable nodes in Udon Graph.)_

The Unity layers that the portal cameras will render. The "Water" or "PlayerLocal" layers will never be shown.

## `textureResolution` (`float`) (property)

_(Use `"_textureResolution"` if accessing via the Get/SetProgramVariable nodes in Udon Graph.)_

The resolution to render the portal cameras at. The valid range is greater than 0 and less than or equal to 1.

A resolution of 1 means the portals will render at the same resolution as the player's screen. A resolution of 0.5 means the portals will render at half the resolution of the player's screen. Etc. Use 1 for "perfect" quality.

## `callbackScript` (`UdonBehaviour`) (field)

An optional script to receive events when a player or object is teleported. See [this page](Callback-Script) for more information on which events are sent.

## `momentumSnapping` (`bool`) (field)

When enabled, the portal will attempt to align the player's momentum/velocity to the orientation of the portal when the player travels through it. For portals that point close to vertically (i.e. almost flat on the ground or on the ceiling), using this setting will pretend the portal is perfectly axis-aligned.

This setting is useful for portals that can be arbitrarily moved by the user (i.e. pickups), because placing the portal perfectly flat with your hand in VR is nearly impossible, so this makes it pretend like they did.

This setting is also good for infinite falling loops or infinite bouncing between two portals on the floor, because it will cancel out horizontal momentum, making it easier for the player to stay in the portal.

The vertical snapping takes effect when the player is looking at the portal. That way, once the player wants to leave the infinite fall/bounce and they look away and start to move, the portal won't cancel out their horizontal momentum and make it hard to leave.

If a portal is on a wall, like a door, this setting can be turned off because it will have nearly no effect.

## `activatePartnerOnTeleport` (`bool`) (field)

When enabled, the partner portal/GameObject is automatically activated when the player is teleported to it.

For best performance, portal GameObjects should be inactive when the player can't see them (e.g. via trigger colliders). However, teleporting to an inactive portal can cause flicker for 1 frame before the trigger detects the player. Immediately activating the portal on teleport via this setting can help.

Enabling this setting also enables automatic "partner preloading". When a portal with this setting first becomes active, it will also activate and then immediately deactivate the GameObject of the partner portal. This causes Unity to load in the partner portal's GameObject, which prevents flicker the first time passing through this portal to the partner. Preloading only works if the partner portal is not parented under an inactive GameObject at the time the preloading occurs.

If automatic partner preloading causes problems for your project, it can be disabled globally by adding the entry `UDONPORTALS_DISABLE_PARTNER_PRELOAD` to the list in `Project Settings > Player > Scripting Define Symbols`. Make sure to change both the "Windows / Mac / Linux" tab and the "Android" tab. After adding the entry, click Apply, wait for Unity to reload scripts, and then in the VRChat SDK menu, click `Utilities > Re-compile All Program Sources` to force U# to recompile. Even if automatic partner preloading is disabled, you can still manually call [`Preload`](#void-preload) on a PortalBehaviour to cause it to preload.

## `deactivateSelfOnTeleport` (`bool`) (field)

When enabled, this portal will be deactivated after the player passes through it.

Having a portal deactive whenever possible helps with performance, so if the player can no longer see this portal after passing through, consider using this setting to disable it automatically.

***

# Advanced public fields and properties of PortalBehaviour

## `viewTexL`, `viewTexR` ([`RenderTexture`](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/RenderTexture.html)) (field)

Portal surface textures. In VR, both Left and Right textures are used. In Desktop, only the Left texture is used.

As of UdonPortals v2.1, the textures are automatically generated at runtime when the portal is first activated. You should leave the fields blank in the inspector unless you have a particular need to use custom Render Textures (e.g. you want a specific color or depth buffer format). If `viewTexR` is left blank, it will be automatically generated using the same properties as `viewTexL`. `viewTexR` is only generated when in VR.

You should not need to change these at runtime, but if you do for some reason, call [`RefreshTextures`](#void-refreshtextures) after changing them.

## `teleportPlaneOffset` (float) (field)

The portal teleports the player when their head tracking point crosses the portal surface plane. This value shifts that plane (for the purposes of teleporting). Positive values move the plane "out" of the portal, so you teleport earlier; negative values move the plane "into" the portal, so you teleport later.

If your portal mesh is a flat plane, it is helpful to have a slight positive offset (about 0.03 is good) for this value so the player teleports slightly before their head crosses the portal surface. This reduces the chance of part of their field-of-view from clipping through the portal surface for 1 frame before getting teleported, causing an annoying "flash". The downside is that if the player walks through the portal backwards, the larger teleportPlaneOffset will mean they'll teleport too early and they'll see more of a flash! There isn't a good way to fix this, which is why I recommend not using a flat mesh.

If your portal mesh is not flat but an inverted cube shape (recommended) then this should be left at 0.

## `useHoloportFix` (bool) (field)

Holoport locomotion breaks the normal method for detecting walking through the portal, and the method for teleporting. There is a fix, but the detection method is a bit of a hack and relies on comparing avatar bone positions to tracking positions. I'm worried that it could possibly cause problems in certain weird use cases (situations where an avatar is moved separately from the viewpoint -- e.g. MMD worlds) so this option lets you disable the Holoport fix if needed.

## `useObliqueProjection` (bool) (property)

_(Use `"_useObliqueProjection"` if accessing via the Get/SetProgramVariable nodes in Udon Graph.)_

Normally portals use an "oblique projection matrix" to solve a problem known as "Banana Juice". It's best described in this video by the team that made the Portal games: https://youtu.be/ivyseNMVt-4&t=1064

tl;dw when rendering the virtual portal camera, the entire world behind the plane of the portal is clipped. Since this plane isn't necessarily parallel to the view plane of the camera, an "oblique near clipping plane" is used.

One downside of using an oblique near clipping plane is it breaks depth-buffer based effects when viewed through the portal. For example, caustics in water shaders won't work (I believe it is resolvable by modifying the water shader to account for the oblique projection, but I don't know how.)

If your scene uses depth-buffer-based effects, _and you avoid Banana Juice by making sure nothing is ever behind your portal_ you may try disabling this setting.

## `obliqueClipPlaneOffset` (float) (field)

The offset, relative to the portal surface, of the oblique near clipping plane of the portal camera. Probably leave this at 0.

Positive values move the plane "out" of the portal; negative values move the plane "into" the portal.

Due to inaccuracies in the stereo separation value, portals without any sort of opaque frame around their edge may have a slightly visible "gap" at the floor when viewed in VR at some angles. If that happens, you can set this to a slightly positive value, e.g. 0.02, which should help. However it has the downside that at very shallow viewing angles, you may see the wall behind the partner portal, if present.

## `obliqueClipPlaneDisableDist` (float) (field)

The oblique near clipping plane is (surprise) a near clipping plane, and as with any normal near clipping plane, the camera cannot be positioned at or in front of it, otherwise all the careful math involved in rendering breaks down. And for reasons I don't understand, it seems to break the the rendering permanently until the camera is reset, even if the camera moves back behind the clipping plane. Also for reasons I don't fully understand, the camera needs to be at least a few cm behind the plane to prevent those issues.

This value is the distance of the portal camera from the clipping plane at which oblique clipping is disabled and the camera renders normally.

If this value is too large, stuff behind the partner portal will pop into view when you get close to the portal. If this value is too small, you'll see weird zfighting artifacts through the portal after you walk through it a few times. 5cm has seemed to work as a good default, but you may need to adjust. This value should never be negative.

## `manualStereoSeparation` (float) (field)

If set to a value > 0, this overrides the stereo separation of the VR portal camera with a custom value. This is essentially only useful for demonstrating the effect of stereo separation on VR rendering.

*This field has no effect by default.* Add `UDONPORTALS_MANUAL_SS` to the list in `Project Settings > Player > Scripting Define Symbols` to enable this field. Make sure to change both the "Windows / Mac / Linux" tab and the "Android" tab. After adding the entry, click Apply, wait for Unity to reload scripts, and then in the VRChat SDK menu, click `Utilities > Re-compile All Program Sources` to force U# to recompile.

## `portalCameraPrefab` ([`GameObject`](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/GameObject.html)) (field)

This should be set to the Portal Camera prefab in the RuntimePrefabs folder of the UdonPortals package. This prefab contains the virtual head camera. It gets instantiated when the portal is enabled, and is destroyed when disabled.

The editor script automatically sets this field to the correct prefab if unset.

The PortalBehaviour component must be disabled and reenabled for changes to this field to take effect at runtime.

## `portalCameraRoot` ([`Transform`](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Transform.html)) (field)

PortalCamera prefab instance. You can set this manually if you need to make some special customization to the portal camera object for only one portal.

If left unset, automatically gets set to a instance of [`portalCameraPrefab`](#portalcameraprefab-gameobject-field).

## `destPosition`, `destRotation`, `destVelocity` (fields)

`destPosition` and `destVelocity` are [`Vector3`](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Vector3.html), `destRotation` is [`Quaternion`](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Quaternion.html).

These are set immediately before sending any [events to the callback script](Callback-Script). (For the "receive" events, these variables are only set on the `sourcePortal`.) The callback script can read these variables to know where the player or object will be teleported to. The callback can also modify these variables to affect the teleport.

In VR, the position and rotation of players are of the AvatarRoot tracking data. In Desktop, they are of the Origin tracking data.

For objects, the position, rotation, and velocity are that of the object's [`Rigidbody`](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Rigidbody.html).

***

# Public methods of PortalBehaviour

## `void SetMaterial(Material mat, PortalBehaviourMaterialMode mode)`

Call this to change the [`Material`](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Material.html) being used by the portal.

If you directly change the material on the [`Renderer`](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Renderer.html) without calling this function, the material will not get updated properly. So always call this function instead of changing the Renderer.

There are a few modes:
* `ApplyInstantiated` (default) - This mode applies an instatiated (copied) material to the Portal's renderer, which allows you to apply the same material to multiple portals without issues, since very portal must have a unique material.
* `ApplyDirect` - Just apply the material as-is to the renderer. You're in charge of making sure portals have unique materials. Can be used to have the portal render on an additional object.
* `DontApply` - Don't apply the material to the renderer at all. The material will still have its properties updated for rendering the portal, so this mode can be used if you want to make the portal render on a separate object instead of the portal's own Renderer.

Since this method takes parameters, it cannot be called from Udon Graph.

## `void RefreshTextures()`

This method must be called immediately after the [`viewTexL` or `viewTexR`](#viewtexl-viewtexr-rendertexture-field) properties are changed while the portal is active. It is harmless, but not necessary, to call this method while the portal is inactive.

## `void Preload()`

Causes the portal's GameObject to activate and then immediately deactivate. This causes Unity to load in the portal's GameObject, which prevents flicker the first time passing through from another portal to this portal. Preloading only works if the portal is not parented under an inactive GameObject at the time `Preload` is called. This function only has an effect the first time it is called, and only if the portal has never been activated previously, since preloading only needs to be done once.