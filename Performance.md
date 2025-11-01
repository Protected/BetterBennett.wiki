The base version of the avatar has the following performance ranks:

- 🟡 **Medium** on **PC**
Due to its complexity, the avatar was design to target the Medium rank. It should load in about a second on most modern PCs.

- 🔴 **Poor** on **Android**
Due to the base avatar's polygon count post-decimation, the Android (Quest) version of the avatar targets an Android rank of Poor. (The same avatar version, unmodified, would rank Good on the PC).

Impostors are supported for users with hardware constraints.

## Technical details

VRChat's performance ranking is fairly *naive* in that it doesn't account for local-only features and toggles. Most features in this avatar are off by default, in such a way that the avatar is more lightweight to remote users than it appears . The user can also toggle off parts of the avatar in order to decrease resource usage.

The following tables detail how avatar limits are allocated to avatar functionality by category:

### Meshes

<table>
  <tr><th>Category</th><th>Meshes</th><th></th></tr>
  <tr>
    <td><b>Main avatar</b></td>
    <td><b>3</b> skinned meshes (2 on Android)</td>
    <td>Mesh separation is required on Android due to animator limitations (in VRChat's whitelisted shaders, parameters cannot be animated separately in separate materials when they are in the same mesh). On PC, it's used for subdividing the avatar's large amount of blendshapes into smaller sets.</td>
  </tr>
  <tr>
    <td><img width="24px" height="24px" alt="Local Only" title="Local Only" src="https://github.com/user-attachments/assets/13af0504-6ac9-4fa1-b253-e4d03658760d"> <b>Local only features</b></td>
    <td><b>1</b> mesh (HUD), <b>1</b> skinned mesh (shortcuts)</td>
    <td>Objects are enabled for the local user when in use, and disabled when nothing requires them.</td>
  </tr>
  <tr>
    <td><img width="24px" height="24px" alt="PC Only" title="PC Only" src="https://github.com/user-attachments/assets/0dd5c83f-6648-41a3-bad1-0e3167558dd2"> <b>Sword</b></td>
    <td><b>1</b> mesh</td>
    <td rowspan="3">Each prop has its own mesh, visible to PC users when the prop is deployed.</td>
  </tr>
  <tr>
    <td><img width="24px" height="24px" alt="PC Only" title="PC Only" src="https://github.com/user-attachments/assets/0dd5c83f-6648-41a3-bad1-0e3167558dd2"> <b>Lucklight</b></td>
    <td><b>1</b> skinned mesh</td>
  </tr>
  <tr>
    <td><img width="24px" height="24px" alt="PC Only" title="PC Only" src="https://github.com/user-attachments/assets/0dd5c83f-6648-41a3-bad1-0e3167558dd2"> <b>Steak</b></td>
    <td><b>1</b> mesh</td>
  </tr>
</table>

### Material slots

<table>
  <tr><th>Category</th><th>Slots</th><th></th></tr>
  <tr>
    <td><b>Main avatar</b></td>
    <td><b>5</b> slots (4 on Android)</td>
    <td>The main avatar uses separate materials for the Body, Outfit, Hair and Eyes. This material separation is required due to animation and shader limitations. In addition, the PC version also uses a material slot for the Vision (on the Quest, the Vision is part of the Outfit and cannot be animated). These materials are always visible.</td>
  </tr>
  <tr>
    <td><img width="24px" height="24px" alt="Local Only" title="Local Only" src="https://github.com/user-attachments/assets/13af0504-6ac9-4fa1-b253-e4d03658760d"> <b>Local only features</b></td>
    <td><b>3</b> slots</td>
    <td>Materials that are not visible to the remote user or Quest users include the HUD, Filters and Shortcuts panel materials. These materials may be persistently visible to the local user if their features are in use. Materials are swapped out otherwise.</td>
  </tr>
  <tr>
    <td><img width="24px" height="24px" alt="PC Only" title="PC Only" src="https://github.com/user-attachments/assets/0dd5c83f-6648-41a3-bad1-0e3167558dd2"> <b>Sword</b></td>
    <td><b>1 + 3</b> slots</td>
    <td>The sword prop uses 1 permanent material slot when deployed. Hit and slash particle systems can use 3 more material slots when active.</td>
  </tr>
  <tr>
    <td><img width="24px" height="24px" alt="PC Only" title="PC Only" src="https://github.com/user-attachments/assets/0dd5c83f-6648-41a3-bad1-0e3167558dd2"> <b>Lucklight</b></td>
    <td><b>1</b> slot</td>
    <td>The follower is a separate object, and therefore uses a material slot when deployed.</td>
  </tr>
  <tr>
    <td><img width="24px" height="24px" alt="PC Only" title="PC Only" src="https://github.com/user-attachments/assets/0dd5c83f-6648-41a3-bad1-0e3167558dd2"> <b>Steak</b></td>
    <td><b>1</b> slot</td>
    <td>Like the follower, the steak is a separate object and uses a material slot.</td>
  </tr>
  <tr>
    <td><img width="24px" height="24px" alt="PC Only" title="PC Only" src="https://github.com/user-attachments/assets/0dd5c83f-6648-41a3-bad1-0e3167558dd2"> <b>Fire particles</b></td>
    <td><b>1</b> slot</td>
    <td>When in use, the fire particle system adds another material slot to the mix.</td>
  </tr>
</table>

### PhysBones

<table>
  <tr><th>Category</th><th>Components</th><th></th></tr>
  <tr>
    <td><b>Main avatar</b></td>
    <td><b>10</b> components (<b>8</b> on Android)</td>
    <td>These drive the various dynamics in the avatar's clothes, as well as his hair. If an item of [[clothing|Clothes]] with an associated PhysBone is disabled, the PhysBone is also disabled. All cosmetic PhysBones can be forcibly disabled under [[System features]].</td>
  </tr>
  <tr>
    <td><img width="24px" height="24px" alt="Android limitations" title="Android limitations" src="https://github.com/user-attachments/assets/bc4ba4d2-a033-4512-8a07-fabf1e719622"> <b>Googly eyes</b></td>
    <td><b>1</b> component</td>
    <td>On PC, Googly Eyes use a PhysBone as a spring.</td>
  </tr>
  <tr>
    <td><img width="24px" height="24px" alt="PC Only" title="PC Only" src="https://github.com/user-attachments/assets/0dd5c83f-6648-41a3-bad1-0e3167558dd2"> <b>Sword</b></td>
    <td><b>2</b> components</td>
    <td>The sword prop uses PhysBones for detecting slashing motions and deploying slashing effects.</td>
  </tr>
  <tr>
    <td><img width="24px" height="24px" alt="PC Only" title="PC Only" src="https://github.com/user-attachments/assets/0dd5c83f-6648-41a3-bad1-0e3167558dd2"> <b>Lucklight</b></td>
    <td><b>1</b> component</td>
    <td>The lucklight's manually positionable flight target is mounted on a PhysBone.</td>
  </tr>
  <tr>
    <td><img width="24px" height="24px" alt="PC Only" title="PC Only" src="https://github.com/user-attachments/assets/0dd5c83f-6648-41a3-bad1-0e3167558dd2"> <b>Steak</b></td>
    <td><b>1</b> component</td>
    <td>When deployed into world space, the Steak is mounted on a PhysBone for positioning.</td>
  </tr>
</table>

### VRAM

Measurements performed with Thry's Avatar VRAM calculator.

<table>
  <tr><th>Category</th><th>Estimated usage</th><th></th></tr>
  <tr>
    <td><b>Main avatar</b></td>
    <td><b>63mb</b> (on PC)</td>
    <td>In its base state, the avatar costs 63mb of VRAM to PC users, which VRChat classifies as `Good`. Most of it is due to texture atlases for the Outfit and associated masks, including the Normal Map, which each have a 2048x2048px resolution (as provided by HoYoVerse). On Android, the Outfit atlas has been downscaled to 1024x1024px, cutting down on VRAM usage. Toggling clothing and body settings on and off has no additional cost.</td>
  </tr>
  <tr>
    <td><img width="24px" height="24px" alt="PC Only" title="PC Only" src="https://github.com/user-attachments/assets/0dd5c83f-6648-41a3-bad1-0e3167558dd2"> <b>Props</b></td>
    <td><b>2.5mb</b></td>
    <td>The combined cost of all of the props is very low; they add less than 3mb of VRAM when they're all enabled.</td>
  </tr>
  <tr>
    <td><img width="24px" height="24px" alt="Local Only" title="Local Only" src="https://github.com/user-attachments/assets/13af0504-6ac9-4fa1-b253-e4d03658760d"> <b>Shortcuts</b></td>
    <td><b>0.75mb</b></td>
    <td>The shortcuts panel has a negligible cost.</td>
  </tr>
  <tr>
    <td><img width="24px" height="24px" alt="Local Only" title="Local Only" src="https://github.com/user-attachments/assets/13af0504-6ac9-4fa1-b253-e4d03658760d"> <b>HUD</b></td>
    <td><b>4mb</b></td>
    <td>The head-up display adds 4mb of VRAM to the local user when enabled, which include 512x512 pixel render textures for the cameras in the corner panel (note that the HUD is enabled by default, but if you disable it the setting will be saved.)</td>
  </tr>
  <tr>
    <td><img width="24px" height="24px" alt="Local Only" title="Local Only" src="https://github.com/user-attachments/assets/13af0504-6ac9-4fa1-b253-e4d03658760d"> <b>Maximized cameras</b></td>
    <td><b>8mb</b></td>
    <td>Maximizing the avatar camera will swap to a high resolution render texture setup that adds a not insignificant 8mb of VRAM cost to the local user on top of the HUD cost.</td>
  </tr>
</table>
