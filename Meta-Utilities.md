The MetaUtil-class is for setting more internal stuff in minecraft. For example, you can edit the name or the description (lore) of items.

ItemStacks
==========

There is a bunch of methods for changing values of item stacks:

    public static String getName(ItemStack itemStack)
    public static void setName(ItemStack itemStack, String name)
    public static List<String> getDescriptions(ItemStack itemStack)
    public static void setDescriptions(ItemStack itemStack, List<String> descriptions)
    public static void setDescriptions(ItemStack itemStack, String... descriptions)

You can get and set the name and the descriptions of an ItemStack. Every description entry in the list is one description line, so you can make unlimited description lines.

If you don't want to have the italic (name) and italic-purple (description) font, you can simply add the ChatColor.RESET before the name and every list entry. That will reset all formats and you can use your own.

Names above Players' heads
==========================

This feature is disabled temporarily! View [this commit](https://github.com/QuarterCode/QuarterBukkit/commit/0ed36373e5c4ada3af65b06bba408332e5a1c957) for more detailed information.

You can change the name shown above the player's head with this method:

    public static void setShowName(Player player, String name)

You can e.g. change the color of the shown name.