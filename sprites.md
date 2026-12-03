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

Start with a PNG containing one horizontal row of equal-sized frames, with one pose per column. The leftmost frame will be the standing pose.

#### 1. Start a project and import the sprite

1. Open GameMaker and choose **New → Game → Blank Pixel Game**. Name the project, choose a save location, and click **Let's Go!**
2. In Finder or File Explorer, name your PNG `spr_player_strip2.png` for two columns. Replace `2` with your column count. For example, eight columns use `spr_player_strip8.png`.
3. Drag the PNG into the **Asset Browser** on the right. Double-click the new `spr_player` asset. In the Sprite Editor, check that you see one frame per column.
4. Above the sprite preview, open the dropdown beside the **Origin** X and Y boxes and choose **Bottom Centre**. This anchors the character at its feet when it turns.

#### 2. Create the player object

1. Right-click an empty spot in the **Asset Browser** and choose **Create → Object**. If the option is hard to find, close the menu and press **right Option + O** on Mac or **right Alt + O** on Windows. Name the object `obj_player` and press **Enter**.
2. In the **Object Editor**, click the **Sprite** box and select `spr_player`.

#### 3. Add the Create event

In `obj_player`'s **Events** panel, click **Add Event → Create**. Choose **GML Code** if prompted. This code runs once when the player appears. Paste it into the event and set `sheet_columns` to the number in your PNG filename. Set `right_facing_scale` to match the way your artwork faces.

```gml
sheet_columns = 2;       // Number of columns in your sheet.
move_speed = 3;          // Pixels to move per game step.
right_facing_scale = -1; // Use -1 for left-facing art, 1 for right-facing art.

image_xscale = right_facing_scale; // Start facing right.
image_speed = 0;                   // The Step event will advance the frames.
```

#### 4. Add the Step event

In the same **Events** panel, click **Add Event → Step → Step**. Paste this code. It runs every game step.

** THE BELOW IS GML**

// Read the arrow keys. Right increases x, and down increases y.
var move_x = keyboard_check(vk_right) - keyboard_check(vk_left);
var move_y = keyboard_check(vk_down) - keyboard_check(vk_up);
var input_length = point_distance(0, 0, move_x, move_y);

// Mirror the sprite for left or right. Moving straight up or down keeps its facing.
if (move_x != 0) {
    image_xscale = move_x * right_facing_scale;
}

if (input_length > 0) {
    // Keep diagonal movement at the same speed as horizontal or vertical movement.
    x += move_x * move_speed / input_length;
    y += move_y * move_speed / input_length;

    // Show each frame for eight steps and wrap to the first after the last column.
    image_index = (image_index + 1 / 8) mod sheet_columns;
} else {
    image_index = 0; // Show the standing pose when stopped.
}


#### 5. Place the player and run

1. In the **Asset Browser**, double-click `Room1`. Select **Instances** in the room's **Layers** panel.
2. Drag `obj_player` from the Asset Browser into the middle of the room.
3. Click **Run ▶** in the top toolbar, then click inside the game window. Use the arrow keys to walk. Try moving left, then straight up. The character should keep facing left as it moves up. Release the keys to see the standing pose.
