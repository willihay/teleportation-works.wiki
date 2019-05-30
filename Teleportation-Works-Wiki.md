![Welcome to the Teleportation Works Wiki](https://raw.githubusercontent.com/willihay/teleportation-works/1.12/assets/project/tpworks_banner.png)

> <strong><em>~~ Unlock the secrets of the Endermen! ~~</em></strong>

<p>Teleportation Works is a mod that focuses on providing you, the weary traveler or hunter, with magical tools of teleportation. Craft <strong>Teleport Beacons</strong> and place them in your favorite locations in the world - in ANY dimension - so you or anyone else can teleport to them later using a <strong>Wand of Teleportation</strong> or even the area effect <strong>Splash Potion of Teleportation</strong>. Throw one of these potions at an entity, or shoot them with a <strong>Tipped Arrow of Teleportation</strong> from any bow, and instantly teleport the target to your active teleport destination. So many possible uses, and more to come!</p>

<strong>General Usage</strong>
<p>When you right-click a newly placed beacon with your wand, it will activate (for you) and be added to <em>your</em> network of teleport destinations. Using this same process, you can also activate beacons that other players have placed. Subsequent clicks on a beacon will toggle their inclusion in your network. Your Overworld spawn bed is also added to your teleportation network automatically.</p>

<p>This collection of teleport destinations is stored separately for each player, therefore a beacon that is active for you is not necessarily active for anyone else. At any time, there is always one destination that is considered your <em>active</em> <em>destination</em>. Right-click in the air with the wand to display your current active destination. If that beacon or spawn bed cannot be found in the world, its name will appear grey instead of green. Shift-click (sneak) with the wand to cycle to the next destination in your network and make that one the active destination.</p>

<p>When you're ready to teleport to your active destination, with your wand equipped in either hand, hold down the "use button" to start charging it - same as you would to shoot an arrow from a bow. Once the wand is fully charged you will immediately teleport. If you try to teleport to a beacon that is no longer placed in the world (e.g. it is in a player's inventory, in a chest, it was destroyed), it will be removed from your network.</p>

<p>Note that teleporting uses up some of the durability of the wand! You might want to enchant it with Unbreaking and Mending to make it last longer before it needs to be repaired.</p>

<p><strong>Crafting</strong></p>
<img src="https://raw.githubusercontent.com/willihay/teleportation-works/1.12/assets/project/tpworks_recipes.png" alt="Recipe Table" width="600" height="836">

<p>&nbsp;</p>
<p><strong>Special Usage</strong></p>
<em>Potions and Arrows In Dispensers</em>
<p>Both the <strong>Splash Potion of Teleportation</strong> and the <strong>Tipped Arrow of Teleportation</strong> can be used in dispensers. To be effective, you must set the teleport destination on the dispenser itself. To do so, shift+click (sneak) the dispenser with your <strong>Wand of Teleportation</strong>. Your currently active teleport destination will be set and stored in the dispenser. This is the destination where entities will be teleported if they are hit by a <strong>Tipped Arrow of Teleportation</strong> or in the splash range of the <strong>Splash Potion of Teleportation</strong> thrown from a dispenser. Later, if you wish to clear the dispenser's teleport destination, first make your spawn bed your active teleport destination, then shift+click on the dispenser again. Since spawn beds cannot be used as destinations for the dispenser, this will clear the dispenser's teleport destination setting. Alternatively, the dispenser's teleport destination will be cleared if you pick it up.</p>

<em>Teleporting While Riding Horses, Minecarts, and Boats</em>
<p><ul>
<li>When you throw a <strong>Splash Potion of Teleportation</strong>, entities within the splash range that were riding other entities will still be riding them when the teleportation has completed, i.e. both entities will be teleported with their riding status preserved.</li>
<li>When you teleport using your <strong>Wand of Teleportation</strong>, you will still be riding any <em>living</em> entity that you were riding before the teleportation began. Non-living entities such as minecarts and boats that you were riding, however, will be left behind.</li>
<li>When a <strong>Tipped Arrow of Teleportation</strong> hits an entity that is riding another entity, only the living entity that was hit will be teleported. Non-living entities and entities that were not hit by the arrow are not teleported.</li>
</ul></p>

<p><em>Renaming Beacon in Anvil</em></p>
<p>Teleport beacons are assigned a random name (letter + two digits) when they are first placed. You may find it useful to rename them using an anvil. Beacons can be picked up, renamed, and set down again at any time. If they were in your destination network before you renamed them, they will still work once you've set them back down. You do not need to re-add them to your network. The name will be updated automatically for other players, too, once those players attempt to list it, use it, or switch to it.</p>
<p>&nbsp;</p>

<p><strong>Console Commands</strong></p>
<p>There are several console commands available for managing your teleport destinations. They all begin with "/td".</p>
<ul>
<li><strong>/td list [#]</strong> - list all teleport destinations [or a destination specified by number] in your network, including name, location, and dimension</li>
<li><strong>/td delete #</strong> - deletes a teleport beacon from your network</li>
<li><strong>/td delete all</strong> or <strong>/td delete *</strong> - deletes ALL teleport destinations from your network EXCEPT for your Overworld spawn bed</li>
<li><strong>/td next [#]</strong> - changes active teleport destination to the next one in your list [or advances by # destinations]</li>
<li><strong>/td prev [#]</strong> - changes active teleport destination to the previous one in your list [or backs up by # destinations]</li>
<li><strong>/td #</strong> - changes active teleport destination to the number specified (as listed using /td list)</li>
</ul>
<p>&nbsp;</p>

<p><strong>Mod Options</strong></p>
<p>Currently there is 1 mod option, settable by using the Mod Options interface in your launcher: You can turn on the inclusion of Teleportation Works items in your world's spawn chest. (Off by default.) This is only applicable when a new world is created with a spawn chest.</p>
<p>&nbsp;</p>

<p><strong>Mod Usage</strong></p>
<p>You have permission from the author to include this mod in mod packs, so long as no money is charged for said mod pack. Credit for the mod and a link to this project page is requested to be included with your distribution.</p>
<p>&nbsp;</p>

<p><strong>Future Plans</strong></p>
<p>Some additional items and features that are planned include:</p>
<ul>
<li>Version for Minecraft 1.13</li>
<li>More configuration options</li>
<li>Additional wand effects</li>
<li>Teleport Rail</li>
<li>Bow of Teleportation (stores its own separate teleport destination)</li>
<li>Fast Wand of Teleportation</li>
<li>...and more!</li>
</ul>