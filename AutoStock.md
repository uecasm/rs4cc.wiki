AutoStock is an updated version of the [[Storage Monitor]] program.  It's already included by default when using 1.1.0 or newer of the mod.

It will show the amount of items currently stored vs. a target level that you specify, and (if the system knows how to) will automatically craft more items if the storage is below the target.

It supports both items and fluids (both monitoring and crafting), and limited support for items with NBT.
(The AE2 version doesn't support fluid crafting, of course; but you can still monitor fluid levels.)

# Setup

![](https://i.imgur.com/si3GRWg.png)

You need an Advanced Computer plus some Advanced Monitor blocks, plus the Refined Storage Peripheral block.  (Standard versions of the computer and monitor will also work somewhat, but with reduced functionality.  It's only a little gold, just use the Advanced versions.)

The RS Peripheral and one of the Monitor blocks must be touching the computer (or you need to set up some wired modem links) but they can be on any side, although the arrangement above is preferred.

The monitor should be a minimum of 2 blocks wide (3 is recommended), and a minimum of 1 block high (add more height if you want more items).

The RS Peripheral block needs to be connected to your Refined Storage network, via cable or touching another connected RS block.

(For AE2, the installation is the same except that you need the ME Peripheral block and an ME network, of course.)

# Code

No installation is required beyond installing the mod (v1.1.0+) itself -- when a computer boots up attached to an RS Peripheral then it automatically contains the `autostock` and `stock` programs.

But you'll probably want to `edit startup` and set it to:

```
shell.run("stock", "start")
```

# Configuration

The `stock` program is used to manage the stock list and other settings.  Use `help stock` to see the available commands.

But for some quick examples:

* `stock` -- displays the current stock list
* `stock item "Stone Bricks" 128` -- keep 2 stacks of stone bricks in stock from now on
* `stock fluid astralsorcery:liquid_starlight 8` -- keep 8 buckets of Liquid Starlight in stock
* `stock delete 4` -- stop stocking the 4th item in the list
* `stock move 3 1` -- move the third item to the top of the list (this is just for the monitor display, the order doesn't really affect operation)

By default it will try to keep Sand, Glass, and Stone Bricks in stock, but you can change this to whatever items/fluids and quantities that you like.

# Usage

Start the program by running `stock start`, or by rebooting the computer (if you've set it to run in the startup file).  If you're using an Advanced Computer, it launches in the background (you can click on its tab to see its log messages), and you can continue entering stock commands in the shell that will take effect at the next refresh.

When the program is running (and RS is online), it displays the names of the items and the current and target quantities on the monitor.

Values are shown in green if you have at least the target quantity of the item in the system.
If you don't have enough items, then it shows the values in one of:
* Blue means that there's currently a crafting task running to make more.
* Orange means that the system knows how to make more but it can't currently start a crafting task (likely you're missing some ingredients that it doesn't know how to craft).
* Red means that the system doesn't know how to craft this item at all.

(And yes, it's safe to have it monitor items that it doesn't know how to craft, if you just want to see it go red if your stock runs low.)

You can open the computer console to see a log of what tasks it's kicking off, or problems it encountered.  (To find the exact missing item for the orange state you'll have to use a Grid, however.)

If you're not using an Advanced Computer then you'll have to press ENTER to stop it and enter more `stock` commands to edit the list; on an Advanced Computer you can update the settings without stopping it.

# Known Issues

It will somewhat deliberately "overshoot" the target sometimes -- mostly when you're taking stacks out to do manual crafting, as it will start a refill based on how much you removed, and then you'll presumably put some of it back.  It could cancel the craft at this point but it deliberately doesn't, under the theory that if you're doing crafting with it then you'll probably be doing it again later, and having more of the item on hand never really hurts (until you're short on storage space, anyway).

Items/fluids with NBT data are supported, but they can be a bit finicky (for both RS and this), so it works best for plain items without NBT.  Items with more than one tag are especially troublesome.  Sometimes you'll have luck deleting any existing stock entries for the item, putting one into storage, and trying to add it again; other times they just won't work reliably and you'll need to find another solution (such as using a Detector).  Hopefully, this should be rare.

Because this program is part of the computer's rom, you can't directly edit it.  However, if you want to customise it, this is still possible: you can copy the program to the root directory and edit that version; it will be found before the one in rom.  Consider posting a PR or issue with your changes if they're potentially useful to other people, so they could be incorporated into a future version.