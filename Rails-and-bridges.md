A **Field Rail** projects toward a second rail facing it. For a bridge, mount the rails on two walls across the gap. For a tall doorway, mount them on the floor and the underside of the lintel. Either pair can be up to 20 blocks apart, measured between the two rails. [Rail recipe](https://github.com/shikyo13/Field-Emitters/wiki/Crafting-recipes#field-rail)

## Build a walkable bridge

1. Start with a shallow gap so you can reach both sides. Place a solid mounting block on each bank at walking height.
2. Click the **inside vertical face** of each mounting block with a Field Rail. Stand in the gap if that makes the face easier to reach. The two rails should look directly at one another across the gap, at the same height.
3. For a wider bridge, add more mounting blocks alongside the first pair and place a matching pair of rails on each row. Three pairs make the three-block-wide bridge below.
4. Supply energy to a connected rail. Right-click it, choose **Presets → Bridge** and select **Apply to network**.
5. Wait for the surface to form. Step onto it from the bank. It meets the top of the mounting blocks and supports the owner too. From below you can jump up through it.

![Three pairs of rails mounted on opposite banks, with arrows showing which way each rail faces](https://raw.githubusercontent.com/wiki/shikyo13/Field-Emitters/images/bridge-layout.png)

**The Bridge preset changes the blocking rules.** It blocks downward movement, includes the owner and turns contact damage off. Use it before adding custom filters. If you later turn on **Skip owner**, you can fall through your own bridge. Losing power also removes the walking surface.

![Crossing the active rail bridge](https://raw.githubusercontent.com/shikyo13/Field-Emitters/main/docs/gallery/crossing-a-bridge.gif)

![The same banks before and after applying the Bridge preset, with the rails facing each other and a player walking on the finished field](https://raw.githubusercontent.com/wiki/shikyo13/Field-Emitters/images/bridge-before-and-after.jpg)

## Seal a doorway

1. Place a rail on the floor inside the doorway, facing up. Attach the second rail directly above it to the underside of the lintel, facing down.
2. Repeat across the width of the doorway. Each floor rail needs a partner above it.
3. Connect energy and open **Field → Field shape**. Choose the vertical wall that runs across the opening. **North / South** and **East / West** name the sides the wall faces.
4. Pick what the door stops under **Blocking**. Apply the changes. Test by walking through the doorway in the selected travel direction with an entity the filter matches.

![Several Field Rails built into a doorway](https://raw.githubusercontent.com/wiki/shikyo13/Field-Emitters/images/rails-doorway.jpg)

**Field shape** changes the orientation only. The **Bridge** preset also sets up the walking rules and is available on wall-mounted rails. If you're wiring a sensor to several rails, **Connections** gives you the coordinates of the rail that sends the signal. [Wire the sensor](https://github.com/shikyo13/Field-Emitters/wiki/Sensors-and-redstone)

## Cover a rectangular opening

Place a Corner Field Rail at each corner. Each needs two solid mounting faces at right angles, with both arms pointing toward the other corners. Use two upright faces per corner for a horizontal floor. For a vertical window, use a side wall and a floor or ceiling. Choose **Presets → Bridge** to raise a horizontal field to walking height, then apply it.

![A hatch framed by four Corner Field Rails](https://raw.githubusercontent.com/shikyo13/Field-Emitters/main/docs/gallery/hatch-with-four-corner-field-rails.jpg)
