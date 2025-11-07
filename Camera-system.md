The camera system controls the secondary camera view displayed [[in the HUD|Features#-hud-head-up-display]]. It has several camera modes meant to help the user better perceive what's going on around them. All parts of the camera system are <img width="24px" height="24px" alt="Local only" title="Local only" src="https://github.com/user-attachments/assets/13af0504-6ac9-4fa1-b253-e4d03658760d"> **Local only**.

## Camera render modes

**Minimized**: By default, when cameras are enabled, the camera view will appear in the bottom right quadrant of the HUD.

**Maximized**: Toggle Maximized in the menu to instead render the camera view in front of your whole viewport, in higher resolution (this costs [[additional VRAM|Performance#vram]]).

The [[Control gesture|System-toggles#control-gestures]] `Left HandGun` can be used to flip between minimized and maximized cameras on the fly.

**Semitransparent maximized**: Hold `Right RockNRoll` for about a second to turn the maximized view into semitransparent maximized. This is especially useful for displaying minimaps on top of the real VRChat camera. Semitransparent view automatically toggles off if you switch from maximized to minimized, so it works best if you have maximized set in the menu.

## Camera modes

The following camera modes are available in the avatar. Only one mode can be used at a time:

### Mirror cameras 

Cameras that show your own avatar's mirror view over a transparent background.

- **Front**: Shows the front of your avatar at an angle (at rotation 0).
- **Face**: Shows a close-up of your avatar's face. Convenient for checking if you are using the correct facial expression.
- **Back**: Shows the back of your avatar at an angle (at rotation 0).
- **Interactions**: Similar to **Front**, but also displays other players, items and pickups.

### Top-down cameras

Cameras that show the world from above, centered on you.

- **Minimap (indoors)**: Orthographic camera that shows a map of your surroundings. The near clipping plane is positioned close to your head, thereby slicing off the roofs of buildings and letting you see inside them.
- **Minimap (outdoor)**: Orthographic camera that shows a larger map of your surroundings. The near clipping plane is positioned far from your head, so roofs and tall buildings will be seen from the outside.

Minimaps show your own position tinted in green and the positions of other players tinted in red. 

- **Surroundings**: Shows your close surroundings from above. 

### Inside-out cameras

Regular perspective cameras facing the world around you.

- **Forward (binoculars)**: In its default state, this camera provides a view similar to your avatar's viewpoint.
- **Forward X-Ray**: The same perspective as the Forward camera, but players locations are tinted red (as in the minimap views) and visible through walls.
- **Forward Super See-through**: Shows players, items and props through walls, not tinted.
- **Backward**: Eyes in the back of your head!
- **Lucklight**: Can be activated in the [[Lucklight menu|Props#lucklight]]. Shows the view from the eyes of your Lucklight follower.

As you **lie down on the floor**, Inside-out cameras are pulled away from your head and pitched downwards such that they show a view forward along your body, legs and feet. This can be used to see what's in front of you or behind you even when your actual VRChat view is facing up.

## <img width="24" height="24" alt="eyeswap_mini" src="https://github.com/user-attachments/assets/0dc05089-59d7-461d-8dc4-adf86e859ef6" /> Smart camera overrides

If your camera system is enabled (not **off**) and **Smart cameras** are toggled on in the menu, certain features will temporarily override your camera view with a different camera mode. This icon will be displayed on top of the minimized camera view to indicate that the view is being overridden.

Camera overrides include:

- **Face camera for face gesture**: Automatically shows the **face** camera while making a [[face gesture|Facial-Expressions-system#face-gestures]]
- **Front interactions camera**: Shows the **interactions** camera when certain [[Interactions]] from other players are taking place
- **Detectors camera**: If another user triggers your [[detectors|Features#detectors]], this override will switch to the **backward** camera and point it in the user's general direction. While the system is not perfect, it can point in 7 different directions behind you and to your sides.
- **Lucklight action camera**: Automatically shows the view from your **lucklight** follower when it is performing an action (flight pattern). 

### Pin camera override

This [[control gesture|System-toggles#control-gestures]] converts a camera override mode into the current (permanent) camera mode. There are two different gestures depending on whether the base view is minimized or maximized:

- **Minimized**: `Left HandGun + Right HandGun`
- **Maximized**: Pull the `Right trigger` all the way down

## <img width="24px" height="24px" alt="VR only" title="VR only" src="https://github.com/user-attachments/assets/af44356e-32ca-4232-aa44-cbe5f0d7cdcd"> Zoom and rotation

Some camera modes can be zoomed or rotated! The following [[control gestures|System-toggles#control-gestures]] control camera zoom and rotation:

- **Zoom**: `Left HandGun + Right trigger` (no pull for default, maximum pull for maximum zoom)
- **Rotation**: `Left Victory + Right trigger` (no pull for 0 degrees of rotation, maximum pull for 360 degrees of rotation).

Zoom and rotation have the following effects depending on the camera type:

- **Mirror cameras**: Can't be zoomed. Rotation will move the camera in a circle around the avatar, keeping the view target centered on the avatar.
- **Top-down cameras**: Zoom will pull the view outwards, farther away from the avatar, thus displaying more of the world. Rotation will rotate the map. In the default rotation the player is always facing **up**.
- **Inside-out cameras**: Zoom will narrow the field of view, making distant objects larger. Rotation will look all the way around you.