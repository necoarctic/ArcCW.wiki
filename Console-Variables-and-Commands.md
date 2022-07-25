# Console Variables
## Serverside
| ConVar | Default | Description |
| -- | -- | -- |
| arccw_enable_customization | 1 | Enable customization. Set to 0 to disable and -1 to also hide the customization HUD entirely.
| arccw_enable_penetration | 1 | Enable bullet penetration.
| arccw_enable_ricochet | 1 | Enable bullet ricocheting off surfaces.
| arccw_enable_dropping | 1 | Enable attachment dropping (right click attachment in menu).
| arccw_enable_sway | 1 | Enable weapon aim sway.
| arccw_bodydamagemult_cancel | 1 | Cancel gamemode-specific limb damage multipliers if the weapon has its own multiplier table.
| arccw_attinv_lockmode | 0 | Once owned, players can use attachments as much as they like.
| arccw_attinv_free | 1 | All attachments can always be used.
| arccw_attinv_loseondie | 1 | All attachments reset on death. If set to 2, drops all attachments in a box.
| arccw_atts_spawnrand | 0 | Randomly give attachments to player spawned SWEPs.
| arccw_atts_ubglautoload | 0 | Automatically load underbarrel weapons when attached.
| arccw_atts_pickx | 0 | Limit weapons to this many maximum attachments. 0 = disable system.
| arccw_npc_replace | 0 | Replace NPC weapons with ArcCW weapons.
| arccw_npc_atts | 1 | Randomly give NPC weapons attachments.
| arccw_truenames | 1 | Use true names instead of fake names, where applicable. Requires restart.
| arccw_equipmentammo | 1 | Generate unique ammo types for throwables.
| arccw_equipmentsingleton | 0 | Make grenades and equipment not use ammo, and remove themselves on use.
| arccw_equipmenttime | 180 | How long equipment such as Claymores will remain on the map before self-destructing.
| arccw_mult_damage | 1 | Multiplier for damage done by all weapons.
| arccw_mult_npcdamage | 1 | Multiplier for damage done by weapons used by NPCs.
| arccw_mult_hipfire | 1 | Multiplier for hip fire spread.
| arccw_mult_reloadtime | 1 | Multiplier for how long weapons take to reload.
| arccw_mult_sighttime | 1 | Multiplier for how long weapons take to enter sights.
| arccw_mult_rpm | 1 | Multiplier for how fast weapons fire. May be disastrous on performance.
| arccw_mult_range | 1 | Multiplier for range of all weapons.
| arccw_mult_recoil | 1 | Multiplier for recoil of all weapons.
| arccw_mult_accuracy | 1 | Multiplier for mechanical inprecision of weapons.
| arccw_mult_movedisp | 1 | Multiplier for moving inaccuracy of weapons.
| arccw_mult_penetration | 1 | Multiplier for how far weapons should penetrate.
| arccw_mult_startunloaded | 0 | All weapons spawn unloaded.
| arccw_mult_shootwhilesprinting | 0 | Allow any weapon to shoot while sprinting.
| arccw_mult_defaultammo | 3 | Multiplier for default ammo supply.
| arccw_mult_attchance | 1 | Multiplier for random attachment chance on NPCs and in TTT.
| arccw_mult_heat | 1 | Multiplier for how much heat increases per shot on certain weapons.
| arccw_mult_sway | 1 | Multiplier for how much sway exists when in sights.
| arccw_mult_malfunction | 1 | Multiplier for how often malfunctions occur.
| arccw_mult_meleedamage | 1 | Multiplier for melee damage.
| arccw_mult_meleetime | 1 | Multiplier for melee speed.
| arccw_add_sway | 0 | Add this much sway to all weapons.
| arccw_mult_bottomlessclip | 0 | Enable bottomless clip.
| arccw_mult_infiniteammo | 0 | Enable infinite reserve ammo.
| arccw_mult_crouchdisp | 1 | Multiplier for hip dispersion while crouching.
| arccw_mult_crouchrecoil | 1 | Multiplier for recoil while crouching.
| arccw_mult_movespeed | 1 | Multiplier for how much weapons should affect your regular movespeed.
| arccw_mult_movespeedads | 1 | Multiplier for how much weapons should affect your movespeed while aiming down sights.
| arccw_mult_movespeedfire | 1 | Multiplier for how much weapons should affect your movespeed while firing them.
| arccw_override_crosshair_off | 0 | Set to true to force everyone's crosshairs off.
| arccw_override_hud_off | 0 | Set to true to force everyone's HUDs off.
| arccw_override_nearwall | 1 | Disable barrel length and near-walling.
| arccw_override_lunge_off | 0 | Disable melee lunging.
| arccw_ammo_detonationmode | 2 | The type of ammo detonation to use. -1 = don't explode, 0 = simple explosion, 1 = fragmentation, 2 = full
| arccw_ammo_autopickup | 1 | Whether to pick up ammo when walking over in addition to pressing Use.
| arccw_ammo_largetrigger | 1 | Whether to use larger trigger boxes for ammo, similar to HL2. Only useful when autopickup is true.
| arccw_ammo_rareskin| 0.08 | Chance for a rare skin to appear. Only specific models have these.
| arccw_ammo_chaindet | 1 | Whether to allow ammoboxes to detonate each other. If disabled, they will still be destroyed but !explode.
| arccw_ammo_replace | 0 | If enabled, all vanilla ammo entities will be forcefully replaced with ArcCW equivalents.
| arccw_mult_ammohealth | 1 | Multiplier for how much health ammo boxes have. Set to -1 for indestructible boxes.
| arccw_mult_ammoamount | 1 | Multiplier for how much ammo are in ammo boxes.
| arccw_limityear_enable | 0 | Limit the maximum year for weapons.
| arccw_limityear | 0 | Limit the maximum year for weapons.
| arccw_doorbust | 0 | Whether to allow door busting. 1 - break down, 2 - open only
| arccw_doorbust_threshold | 80 | The amount of damage needed to bust a normal sized door.
| arccw_doorbust_time | 180 | The amount of time to keep the door busted by.
| arccw_driveby | 0 | Enable special checks that allow you to fire out of vehicles (assuming some vehicle weaponizer addon exists).
| arccw_clicktocycle | 0 | Whether to make it so left clicking after shooting cycles instead of on mouse release.
| arccw_throwinertia | 1 | Set to make throwable equipment inherit the player's velocity.
| arccw_bullet_enable | 0 | Use physical bullets with drop and travel time.
| arccw_bullet_velocity | 1 | Multiplier for physical bullet muzzle velocity.
| arccw_bullet_drag | 1 | Use physical bullets with drop and travel time.
| arccw_bullet_lifetime | 10 | Maximum physical bullet lifetime.
| arccw_bullet_gravity | 600 | Default gravity of physical bullets.
| arccw_weakensounds | 0 | Reduce all weapons' firing volume by this much decibels, making it easier to hide shooting sounds. Clamped to 60-150dB.
| arccw_desync | 0 | Turning this on prevents cheaters from predicting the bullet direction/spread, making the nospread cheat useless.
| arccw_aimassist | 0 | Enable A I M B O T
| arccw_aimassist_head | 0 | My advice for you: aim for the head!
| arccw_aimassist_cone | 5 | The angle of the cone within which targets can be seeked.
| arccw_aimassist_distance | 1024 | The distance within which aim assist will trigger.
| arccw_aimassist_intensity | 0.5 | How strong the assist is.
| arccw_malfunction | 1 | Enable random malfunctions. Set to 2 to enable on weapons without jam animations as well.
| arccw_attinv_giveonspawn | 0 | Give this many random attachments to players on spawn.
| arccw_reloadincust | 0 | Allow players to reload when customizing.
| arccw_freeaim | 0 | Enable free aim (also reduces hip dispersion to compensate). Set to 2 to not compensate for hip dispersion.
| arccw_reloadatts_mapcleanup | 0 | Whether to reload ArcCW attachments on admin clean up.
| arccw_reloadatts_registerentities | 1 | Register attachment entities. This may increase time to reload attachments.
| arccw_reloadatts_showignored | 0 | Whether to include attachments set to Ignore.
| arccw_dev_debug | 0 | Developer debug HUD showing cool time shit.
| arccw_dev_shootinfo | 0 | Show debug overlay firing information. Only works when developer is set to 1.
| arccw_dev_alwaysready | 0 | Always draw using the ready animation.
## Clientside
_  
***
_  
# Console Commands
## Serverside
### General
### TTT
## Clientside