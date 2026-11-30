## Make two sprite sheets in Piskel for a GameMaker platformer"

Create two single-row PNGs: an **8-frame walk loop** and a **3-frame jump sheet**. The walk loop includes the standing pose. The jump sheet includes the falling pose.

### 1. Draw the walk loop

1. Open [Piskel](https://www.piskelapp.com/) and click **Create Sprite**. The default **32 × 32** canvas is the size of one frame.
2. Use the pencil to draw your character in profile, facing right. Leave the background transparent. Keep the character centered horizontally and the planted foot on the same ground line throughout.
3. Draw frame 1 below. Hover over its thumbnail on the left and click **Duplicate this frame**. Edit the copy to make frame 2. Repeat until you have all eight poses.

| Frame | Pose | What to draw |
|---|---|---|
| 1 | Contact | Right heel forward, left toes behind, left arm forward. |
| 2 | Down | Plant the right foot, bend the right knee, and lower the hips. |
| 3 | **Passing / standing** | Bring the left foot past the planted right leg. Let the legs overlap and the arms hang near the sides so this frame also reads as standing still. |
| 4 | Up | Raise the right heel as the left knee swings forward. |
| 5 | Contact | Left heel forward, right toes behind, right arm forward. |
| 6 | Down | Plant the left foot, bend the left knee, and lower the hips. |
| 7 | Passing | Bring the right foot past the planted left leg. |
| 8 | Up | Raise the left heel as the right knee swings forward. |

4. Watch the preview at **12 FPS**. Frame 8 should lead directly back into frame 1.
5. Click **Export → PNG**. Set **Scale** to **1×** and **Columns** to **8**. Check that **Rows** reads **1**.
6. Under **Spritesheet file export**, click **Download**. Rename the file `spr_walk_strip8.png`. It should measure **256 × 32 pixels**.

### 2. Draw the jump sheet

1. Open **Create Sprite** in a new tab. Use the same **32 × 32** canvas, character size, and facing direction.
2. Draw three frames in order: **rising** (pushing off), **apex** (knees tucked), and **falling** (legs reaching down). Draw the poses in place. GameMaker supplies the movement through the air.
3. Export as above, using **1×**, **3 columns**, and **1 row**. Name the file `spr_jump_strip3.png`. It should measure **96 × 32 pixels**.

### 3. Use the sheets in GameMaker

Drag both PNGs into GameMaker’s **Asset Browser**. The `_strip8` and `_strip3` filenames tell GameMaker how to split them. Give both sprites the same bottom-center origin.

- **Walking:** Loop `spr_walk` at 12 FPS.
- **Standing:** Hold **Piskel frame 3** of `spr_walk`. GameMaker counts from zero, so set `image_speed = 0` and `image_index = 2`. Set `image_speed = 1` when walking resumes.
- **Jumping:** Set `image_speed = 0` and select the `spr_jump` frame that matches the motion: `0` rising, `1` at the apex, `2` falling. Use frame `2` when the character walks off a ledge.