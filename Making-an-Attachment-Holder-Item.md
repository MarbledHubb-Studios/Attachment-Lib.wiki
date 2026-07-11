Before getting started, please take a look at `DefaultedAttachmentHolderItem` and `DefaultedAttachmentHolderArmorItem`. If either of these two suits your needs, you may use it directly or make a new class that inherits from it, in which case you may skip to [Setting Up Attachment Slots](https://github.com/MarbledHubb-Studios/Attachment-Lib/wiki/Making-an-Attachment-Holder-Item#setting-up-attachment-slots).

## Implementing Base Functionality
Implement the interface `AttachmentHolderItem` in your custom item class and add the following code:
```java
    @Override
    public boolean overrideStackedOnOther(@NotNull ItemStack itemStack, @NotNull Slot slot, @NotNull ClickAction clickAction, @NotNull Player player) {
        return AttachmentHolderItem.super.overrideStackedOnOther(itemStack, slot, clickAction, player);
    }

    @Override
    public boolean overrideOtherStackedOnMe(@NotNull ItemStack itemStack, @NotNull ItemStack possibleAttachment, @NotNull Slot slot, @NotNull ClickAction clickAction, @NotNull Player player, @NotNull SlotAccess slotAccess) {
        return AttachmentHolderItem.super.overrideOtherStackedOnMe(itemStack, possibleAttachment, slot, clickAction, player, slotAccess);
    }

    @Override
    public @NotNull Multimap<Attribute, AttributeModifier> getAttributeModifiers(@NotNull EquipmentSlot equipmentSlot, ItemStack itemStack) {
        return AttachmentHolderItem.super.getAttributeModifiers(super.getAttributeModifiers(equipmentSlot, itemStack), equipmentSlot, itemStack);
    }

    @Override
    public void inventoryTick(@NotNull ItemStack itemStack, @NotNull Level level, @NotNull Entity entity, int slotIndex, boolean selected) {
        super.inventoryTick(itemStack, level, entity, slotIndex, selected);
        AttachmentHolderItem.super.inventoryTick(itemStack, level, entity, slotIndex, selected);
    }

    @Override
    public <T extends LivingEntity> int damageItem(ItemStack stack, int amount, T entity, Consumer<T> onBroken) {
        AttachmentHolderItem.super.damageAttachments(stack, amount, entity, onBroken);
        return super.damageItem(stack, amount, entity, onBroken);
    }

    @Override
    public void onDestroyed(ItemEntity itemEntity, DamageSource damageSource) {
        super.onDestroyed(itemEntity, damageSource);
        AttachmentHolderItem.super.onDestroyed(itemEntity, damageSource);
    }

    @Override
    public @NotNull Optional<TooltipComponent> getTooltipImage(@NotNull ItemStack itemStack) {
        return AttachmentHolderItem.super.getTooltipImage(itemStack);
    }
```

## Implementing Armor Functionality
If your holder item is meant to be able to be worn, in order to get the models of the attachments to render alongside the holder's you will have to override `initializeClient` and instantiate a new `IClientItemExtensions` to be accepted by the consumer, in which you will override `getHumanoidArmorModel` and return `AttachmentHolderItem.getArmorModel(baseModel, livingEntity, itemStack, equipmentSlot, original)`, where `baseModel` is your holder's own model.

## Setting Up Attachment Slots
To set up your attachment holder's slots, you must instantiate an array of `AttachmentSlotSettings`. There are three ways to make a new instance of `AttachmentSlotSettings`:
- Using `AttachmentSlotSettings#fromTag`, which will only allow for items with the passed item tag to be placed in this slot. Additionally, you may pass two booleans, one to allow or disallow nested attachments, that is to say, to allow placing a holder item that bears attachments of its own in this attachment slot, which is disallowed by default; and another to decide whether the slot is purely for storage purposes, meaning the stored attachment doesn't affect the holder in any functional way, which is disabled by default. The slot's icon's location is set to `assets/<tag_namespace>/textures/gui/container/attachment_slot/<tag_path>.png`.
- Using `AttachmentSlotSettings#genericSlot`, which will allow for any kind of item to be placed in this slot. Similarly to `fromTag`, you may pass two booleans, one to allow or disallow nested attachments, which are, once again, disallowed by default; and another to decide if the slot is a storage slot, which this time is enabled by default. Generic slots have no icon.
- Simply using the `new` keyword, which will require you to pass a `Function<ItemStack, Boolean>` as the item placement conditions, a boolean to decide if the slot is a storage slot, and a `ResourceLocation` for the location of the slot's icon, or null if it's meant to have no icon.

If you're using one of the defaulted classes, provide this array to the constructor. Otherwise, you must implement the `getAttachmentSlotSettings` method and return the array from it.

To note:
- To be precise, storage slots disable rendering the attachment's armor model if the holder is worn, dealing damage to the attachment if the holder is hurt, and adding the attachment's attribute modifiers to the holder.