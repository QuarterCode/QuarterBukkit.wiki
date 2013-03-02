The select inventory object class is a simple class for creating fancy custom inventories, especially if you want to create selection GUIs.

Creation
========

There's two ways for creating a SelectInventory-object:

Inner Class
-----------

You can simply create an inner class which uses the abstract SelectInventory-class as superclass:

    new SelectInventory(plugin, player, "Title", 9) {

        @Override
        protected void onClick(final String value, final ClickType clickType) {

        }
    };

This actually creates an empty inventory for the final player `player`, the final title `"Title"` and `9` slots. Of course you can define your own values, e.g. you can read the title from a language or message-config system. You can also colorize the title with ChatColors.
Keep in mind the you can only define multiples of 9 as slots.

Subclass
--------

You can also use a subclass if you're code starts to get complicated:

    public class TestSelectInventory extends SelectInventory {

        public Test(Plugin plugin, Player player) {

            super(plugin, player, "Title", 9);
        }

        @Override
        protected void onClick(String value, ClickType clickType) {

        }

    }

This actually creates an empty inventory for the final player `player`, the final title `"Title"` and `9` slots. Of course you can define your own values, e.g. you can read the title from a language or message-config system. You can also colorize the title with ChatColors. You don't have to hardcode your values into the subclass, you can also define variables in the constructor.
Keep in mind the you can only define multiples of 9 as slots.

Fill the Inventory
==================

You can add selection options with a bunch of useful methods:

    public SelectInventory add(final String value, final Material material)
    public SelectInventory add(final String value, final Material material, final int amount)
    public SelectInventory add(final String value, final Material material, final short data)
    public SelectInventory add(final String value, final Material material, final int amount, final short data)
    public SelectInventory add(final String value, final ItemStack itemStack)

    public SelectInventory add(final String value, final Material material, final String name, final String... descriptions)
    public SelectInventory add(final String value, final Material material, final int amount, final String name, final String... descriptions)
    public SelectInventory add(final String value, final Material material, final short data, final String name, final String... descriptions)
    public SelectInventory add(final String value, final Material material, final int amount, final short data, final String name, final String... descriptions)
    public SelectInventory add(final String value, final ItemStack itemStack, final String name, final String... descriptions)

    public SelectInventory add(final String value, final Material material, final String name, final List<String> descriptions)
    public SelectInventory add(final String value, final Material material, final int amount, final String name, final List<String> descriptions)
    public SelectInventory add(final String value, final Material material, final short data, final String name, final List<String> descriptions)
    public SelectInventory add(final String value, final Material material, final int amount, final short data, final String name, final List<String> descriptions)

There are all methods 3 times with different naming parameters.
* No name/descriptions
* Name & Description-Vararg
* Name & Description-List

The parameter value is important for checking the selected item, so you should define it like an ID with additional information. The data represents the `damage`-value in the ItemStack-constructor.

Open/Close the Inventory
========================

You can open or close the visible inventory view with those simple methods:

    public SelectInventory openInventoryView()

    public SelectInventory closeInventoryView()

You can do this as many times you want. This will show up/hide the inventory.

Do the stuff you want
=====================

If a player click on a registered option (see above), the abstract metod `onClick()` get called. The methods holds two parameters:
* The defined value (see above)
* The click type (e.g. left- or right-click, shift-click etc.)

There's an enum for the click type in the class. Currently, there're four values:
* LEFT
* RIGHT
* LEFT_SHIFT
* RIGHT_SHIFT

Every type has three methods which can output the concrete boolean values:

    public boolean isLeft()
    public boolean isRight()
    public boolean isShift()

Example Usage
=============

Basic Demonstration
-------------------

Here's a very basic example with no real function which basically adds 2 items with names to the inventory. If you click them, you will get a message with the name of the item (stored in the value).

    new SelectInventory(plugin, player, ChatColor.DARK_RED + "Example GUI", 9) {

        @Override
        protected void onClick(final String value, final ClickType clickType) {

            closeInventoryView();
            player.sendMessage(ChatColor.GOLD + "Your value: " + ChatColor.AQUA + value);
        }
    }.add("Gold", Material.GOLD_INGOT, ChatColor.GOLD + "Click for Gold").add("Diamond", Material.DIAMOND, ChatColor.AQUA + "Click for Diamond").openInventoryView();

GUI Teleporter
--------------

Here's another example usage of the class which creates an advanced GUI-Teleporter with every player on the server. You can teleport yourself to a player (left click) or teleport a player to your one (right click). This dynamically adds more rows to the inventory if there isn't enough space.

    int slots = Bukkit.getOnlinePlayers().length - 1;
    if (slots <= 0) {
        player.sendMessage(ChatColor.RED + "There is no other player online!");
    } else {
        while (slots % 9 != 0) {
            slots++;
        }

        final SelectInventory inventory = new SelectInventory(plugin, player, ChatColor.DARK_RED + "GUI Teleporter", slots) {

            @Override
            protected void onClick(final String value, final ClickType clickType) {

                closeInventoryView();

                final Player teleportPlayer = Bukkit.getPlayerExact(value);
                if (teleportPlayer.isOnline()) {
                    if (clickType.isLeft()) {
                        player.teleport(teleportPlayer);
                        player.sendMessage(ChatColor.GRAY + "You got teleported to " + teleportPlayer.getDisplayName() + ChatColor.GRAY + "!");
                    } else if (clickType.isRight()) {
                        teleportPlayer.teleport(player);
                        player.sendMessage(ChatColor.GRAY + "You teleported " + teleportPlayer.getDisplayName() + ChatColor.GRAY + " to you!");
                    }
                } else {
                    player.closeInventory();
                    player.sendMessage(ChatColor.RED + "The player " + teleportPlayer.getDisplayName() + ChatColor.RED + " isn't online anymore!");
                }
            }
        };

        for (final Player player2 : Bukkit.getOnlinePlayers()) {
            if (!player.equals(player2)) {
                final ItemStack itemStack = new ItemStack(Material.SKULL_ITEM, 1, (byte) 3);
                final ItemMeta itemMeta = itemStack.getItemMeta();
                itemMeta.setDisplayName(ChatColor.GOLD + player2.getDisplayName());
                itemStack.setItemMeta(itemMeta);

                inventory.add(player2.getName(), itemStack);
            }
        }

        inventory.openInventoryView();
    }