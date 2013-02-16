The InventoryUtil is for handling several inventory-related processes easier. You can e.g. check precisely if an inventory contains an item stack.

Contains
========

You can check precisely if an inventory contains an item stack:

    public static boolean contains(Inventory inventory, ItemStack itemStack)

Contains at Least
=================

You can also check precisely if an inventory contains at least a given amount of item stacks:

    public static boolean containsAtLeast(final Inventory inventory, final ItemStack itemStack, final int minimumAmount)