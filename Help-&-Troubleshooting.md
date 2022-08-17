This page contains useful information on bugs and how-tos for the ArcCW base.  
This page is not complete.

# Checking for Addon Conflicts
- Todo: write this section out.
- Steps include:
  - Checking for legacy addons
  - Disabling half your addons at a time and seeing if the issue has fixed itself.
  - Consulting a list of incompatible addons
  - Mocking the reader for having more than 200 addons

# Cheap Scopes
### "Why are my scopes so blurry?"

- Cheap Scopes may be enabled.
  - This is a different type of scope rendering that may improve performance when using weapons with scopes.
- To turn Cheap Scopes off:
    - Go to **ArcCW**, **Scopes**, and turn off **Cheap Scopes**.
  - Alternatively, the ConVar is `arccw_cheapscopes 0`

# Underbarrel Weapons
### "How do I use my underbarrel weapon?"

- Press your **USE key** and **RELOAD key** at the same time to switch to your underbarrel weapon.
  - By default, the **USE key** is bound to **E** by default, and the **RELOAD key** is bound to **R**.
- Make sure you have the ammo necessary for the weapon.
  - Press your **RELOAD key** while the UBGL is equipped to reload the UBGL.

# Free Attachments
### "Why are my attachments red?"

- Free Attachments may be disabled.
  - This may be due to a server you joined having it disabled.
- To enable Free Attachments:
  - Open your **SPAWNMENU**, and look for the **OPTIONS** tab.
    - Go to **ArcCW**, **Attachments**, and turn on **Free Attachments**.
  - Alternatively, the ConVar is `arccw_attinv_free 1`

# cam.End3D errors
### "Warning: Calling cam.End3D because someone forgot to!"

- You may have an addon conflict.
  - Refer to "Checking for Addon Conflicts".
