## My posts are standing but the gap is empty

1. Right-click a post and read **Overview**. If it reports no compatible emitter in range, check the layout before changing filters. Put the bases on the same north/south or east/west line, up to **20 blocks** apart. Both ends need to be loaded and have compatible ownership.
2. If the field reports no energy, attach a generator or charged cell. **Stored** must cover at least one tick of **Needs**. Check the output side of the cell.
3. Check **Enabled** and **Turn on**. For a simple test use **On** and **Always (while powered)**. A redstone signal supplies no energy.
4. If the status says **Field running**, look under **Appearance → Display options → Show forcefield**. An invisible field can still block you.

For a short layout with an exact energy cost, see [Build your first field](https://github.com/shikyo13/Field-Emitters/wiki/Build-your-first-field).

## A wall stops at a hill

Check for a sudden rise or drop of more than four blocks between neighboring columns. Try stepping the terrain or placing an intermediate post on a landing. A diagonal line between two posts cannot form a wall.

## I fall through my bridge

Mount the rails on opposite **vertical** faces at the same height. Select **Presets → Bridge**, choose **Apply to network** and let it finish forming before stepping on. Choosing **Horizontal floor / ceiling** sets only the shape. If you edited the blocking filter afterward, check **Players**, downward movement and **Skip owner: No**. Also check that the power supply can sustain the bridge. [Bridge layout](https://github.com/shikyo13/Field-Emitters/wiki/Rails-and-bridges#build-a-walkable-bridge)

## My lamp stays dark or misses a crossing

Under **Sensor**, set **Detection** to **Pulse on crossing**, select your target and allow it through **Blocking**. Test by walking completely through the plane. If you own the field, check **Skip owner** on the Sensor tab. For a post wall, wire the **Output side** of the post whose **Connections** page lists the other end under **Field to**. For rails, use the **Redstone output at** coordinates. Several quick crossings extend one pulse. The crossing counter can increase while the lamp is already lit. [Sensor setup](https://github.com/shikyo13/Field-Emitters/wiki/Sensors-and-redstone)

## A filter works for the owner but not for my friend

Check **Blocking → Skip owner** and any **Always allow** or **Always block** entries. Open **Connections** and see whether the affected link has its own rules. Check **Travel directions** too. If the friend has a passage card, make sure the field owner issued it and the field accepts its group. [Access cards](https://github.com/shikyo13/Field-Emitters/wiki/Access-cards-and-permissions)

## The checkpoint ignores items I am carrying

Use **Access → Inventory checkpoint**. Switch it on, list the item under **Contraband item list**, then select an action under **When contraband is found**. For a test, put the item in a normal inventory slot and set **Skip owner** to **No** under **Players & directions**. A dropped-item rule on Blocking or Sensor won't inspect your pockets. [Checkpoint setup](https://github.com/shikyo13/Field-Emitters/wiki/Inventory-checkpoints)

## The dome disappears after I increase its radius

Check **Overview** again. A large shell costs more energy, needs more loaded chunks and has to fit within world height. A full sphere also needs room below the base. Reduce the radius to test the original setup. [Domes and spheres](https://github.com/shikyo13/Field-Emitters/wiki/Domes-and-spheres)

## I cannot edit a field or find it in the manager

Check that you are in the same dimension and the field is loaded. The owner can invite managers under **Access → Field management**. Having a passage card alone won't let you edit the field. If the controls show a locked preset, ask a server operator about that preset. [Field Tuner](https://github.com/shikyo13/Field-Emitters/wiki/Using-the-Field-Tuner)

If the problem persists, include your **Minecraft version, loader, Field Emitters version, the smallest build that shows it, and what happened**. For a rail or wiring problem, include a picture showing both ends and where the energy or redstone connects. [Report an issue](https://github.com/shikyo13/Field-Emitters/issues/new/choose)

## Rain or snow gets through

Check the power supply and **Field → Keep rain out**. Wait for a dome, full sphere or horizontal rail field to finish forming. Vertical walls leave the roof open. Snow that was already there stays on the ground. If you use Immersive Vehicles or G3Project Doors Reborn, update to 1.6.11 for the renderer compatibility fixes.

## Getting help

For help with a build, ask in [ZeroNexus Discord](https://discord.gg/WtDxupYsdZ). A screenshot showing both ends of the field and the Field Tuner settings helps identify the problem.
