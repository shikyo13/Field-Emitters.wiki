For a dome, craft a **Dome Emitter**. One tower projects the entire shell. A Field Emitter is the shorter post used for straight walls. [Tower recipe](https://github.com/shikyo13/Field-Emitters/wiki/Crafting-recipes#dome-emitter)

## Cover a building with a dome

1. Choose the center of the area you want to cover. Leave **seven clear blocks vertically** for the tower itself and place it on the ground.
2. Connect an energy source to its base. Right-click the tower and open **Field**.
3. Set **Shape** to **Dome**. Click **Radius** to choose how far the field should reach from the base. It starts at **12 blocks** and can be set from **8 to 24** in steps of two.
4. Select **Apply to network** and check **Overview** for the power demand. Give the shell four seconds to form after it switches on, then try the **Blocking** rule at its outer edge.

![A powered Dome Emitter](https://raw.githubusercontent.com/shikyo13/Field-Emitters/main/docs/gallery/dome-emitter.jpg)

A dome has an open floor. Its lower edge reaches up to four blocks below the base. For an uneven site, check the downhill side for a gap before relying on the field to enclose mobs.

## Enclose the space below as well

Choose **Field → Shape → Full sphere**, then **Apply to network**. The base of the tower is at the center of the sphere. For a visible lower half, put the tower on a raised platform with room underneath. The full shell has to fit within world height and its chunks must be loaded.

![A white spherical field around a tower on an elevated support](https://raw.githubusercontent.com/wiki/shikyo13/Field-Emitters/images/sphere-smooth-white.jpg)

A sphere of the same radius uses more energy than a dome. If the field drops when you increase the radius, check **Needs** again. **Appearance → Patterns → Formation** changes the startup animation. **Pattern** changes the finished surface. [Appearance and sounds](https://github.com/shikyo13/Field-Emitters/wiki/Appearance-and-sounds)

## Keep rain and snow out

Open **Field**, enable **Keep rain out** and select **Apply to network**. Wait for the field to finish forming. A dome, full sphere or horizontal rail roof keeps precipitation off the blocks below and prevents new snow layers. Existing snow stays put. If power fails, precipitation can reach the ground again.

![Rain falling outside an active dome](https://raw.githubusercontent.com/shikyo13/Field-Emitters/main/docs/gallery/keeping-rain-out.gif)

**Appearance → Response** changes what you see when weather hits a field. Use the **Field** page to change the protection itself.

## Seal a room in Northstar Redux

On Forge 1.20.1 and NeoForge 1.21.1, use a powered field to close an opening while letting players through.

1. Build a room with a solid floor, ceiling and walls. Fill the entire doorway with a field. A dome needs a sealed floor. A full sphere also covers the space below the emitter.
2. Supply a Northstar Redux Oxygen Sealer inside the room with oxygen and rotational power.
3. Open **Blocking**, clear **Players** and apply the change. Keep the field powered and let it finish forming. Oxygen sealing is independent of **Keep rain out**.
4. Point an Oxygen Detector at the air inside. It should stay on as you walk through. If it turns off, check for holes and check power to both the field and the sealer.
