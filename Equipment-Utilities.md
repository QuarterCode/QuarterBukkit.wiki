The EquipmentUtil is for setting the equiptemt of LivingEntities. You can set the held item and armor (you can define blocks as helment, too).

Held Item
=========

You can get and set the held item with this methods:

    public static ItemStack getItem(LivingEntity entity)
    
    public static void setItem(LivingEntity entity, ItemStack itemStack)

Armor
=====

You can get and set the armor with the following methods:

    public static ItemStack getHelmet(LivingEntity entity)
    public static void setHelmet(LivingEntity entity, ItemStack itemStack)
    public static ItemStack getChestplate(LivingEntity entity)
    public static void setChestplate(LivingEntity entity, ItemStack itemStack)
    public static ItemStack getLeggins(LivingEntity entity)
    public static void setLeggins(LivingEntity entity, ItemStack itemStack)
    public static ItemStack getBoots(LivingEntity entity)
    public static void setBoots(LivingEntity entity, ItemStack itemStack)