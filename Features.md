This menu tree collects toggles that control the avatar's functionality. **Local-only features** can be found here.

## <img width="24px" height="24px" alt="Local only" title="Local only" src="https://github.com/user-attachments/assets/13af0504-6ac9-4fa1-b253-e4d03658760d"> HUD (Head-Up Display)

A screen-space layer that displays state, the avatar [[camera|Camera system]] and toast notifications. It's also required for the **compass beacon** to be visible (the compass beacon will still work if the HUD is off, but the compass arrow will be invisible). 

If the HUD master control is disabled, the HUD's material will be swapped off so it doesn't use any VRAM. Additionally, disabling all local features will toggle off the HUD game object as well.

### Icons

Use this toggle to remove icons from the HUD that show the state of **Flight**, **Dash** and **Facial expression**.

### Detectors

The detectors icon lights up to let you know if people are standing behind and close to you, and in what direction. Note that detectors only work if the other user has interactions enabled in their VRChat settings.

Detectors can also trigger a [[camera override|Camera system]].

## <img width="24px" height="24px" alt="Local only" title="Local only" src="https://github.com/user-attachments/assets/13af0504-6ac9-4fa1-b253-e4d03658760d"> Cameras

Change or turn off the in-avatar camera. You can only use one camera mode at a time. If the camera mode is set to off here, all camera-related features will be disabled.

For more information, refer to [[Camera system]].

## <img width="24px" height="24px" alt="Local only" title="Local only" src="https://github.com/user-attachments/assets/13af0504-6ac9-4fa1-b253-e4d03658760d"> Filters

A collection of filters that will change how you view the worlds around you. They only affect your own view - others won't see anything different. Filters may not work well if you run [[Actions]] that move your head.

## <img width="24px" height="24px" alt="PC only" title="PC only" src="https://github.com/user-attachments/assets/0dd5c83f-6648-41a3-bad1-0e3167558dd2"> <img width="24px" height="24px" alt="VR only" title="VR only" src="https://github.com/user-attachments/assets/af44356e-32ca-4232-aa44-cbe5f0d7cdcd"> Hand station

Enables a small **station** (chair) where other users can sit.

- Change your right hand to **first** and pull the **right hand trigger** to extend the station **away from your hand**. 
- Change your right hand to **open hand** gesture to reset the distance to the station back to your hand.

## <img width="24px" height="24px" alt="Local only" title="Local only" src="https://github.com/user-attachments/assets/13af0504-6ac9-4fa1-b253-e4d03658760d"> Drop beacon

Enables the **Compass beacon**. An arrow will appear in your **HUD** that points toward the location right in front of you. As you move around the world, the arrow will turn and tilt to keep pointing at the location you marked. It will also change in color and size when you're farther away from the beacon by 3 metres.

## <img width="24px" height="24px" alt="Local only" title="Local only" src="https://github.com/user-attachments/assets/13af0504-6ac9-4fa1-b253-e4d03658760d"> <img width="24px" height="24px" alt="VR only" title="VR only" src="https://github.com/user-attachments/assets/af44356e-32ca-4232-aa44-cbe5f0d7cdcd"> Shortcuts panel

Adds a row of buttons to your left forearm. Push them with your fingers to quickly toggle some features on and off! The buttons also light up to show state. **The shortcuts panel will only deploy if you are in VR mode.**

- **Flight button**: Lights up if any [[GoGo Loco]] flight is active. Push the button to toggle on GoGo Loco **trigger-based flight**, and push it again to toggle it back off.
- **Mirror camera button**: Lights up if the [[Camera system]] is in mirror mode (showing your own avatar). Push the button to cycle between the camera's *Off* state and various mirror cameras.
- **Top-down camera button**: Lights up if the [[Camera system]] is in top-down (minimap) mode. Push the button to cycle between the camera's *Off* state and various top-down views.
- **Inside-out camera button**: Lights up if the [[Camera system]] is in inside-out mode (showing the world around you). Push the button to cycle betweenm the camera's *Off* state and various inside-out views.
- **Dash button**: Lights up if any [[GoGo Loco]] dash is active. Push the button to cycle between **no dash**, **half speed trigger-based dash** and **full speed trigger-based dash**.

## System toggles

Enable and disable Android-compatible avatar functionality. Please refer to the [[System toggles]] page.