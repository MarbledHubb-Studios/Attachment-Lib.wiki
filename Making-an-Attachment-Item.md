Any item may be used as an attachment as long as it meets the conditions required for it to be placed in a specific attachment slot. However, you may want your custom items to have specific functionality related to being used as attachments, in which case, you can implement the `AttachmentItem` interface. This will provide your custom item with the following methods:
- `onEquipInAttachmentSlot`: Called when the item is equipped in an attachment slot.
- `onUnequipFromAttachmentSlot`: Called when the item is unequipped from an attachment slot.
- `onAttachmentEquipInEquipmentSlot`: Called when the item is equipped in an equipment slot. That is to say, when its holder is equipped in an equipment slot, or when it is equipped in a holder that is currently in an equipment slot.
- `onAttachmentUnequipFromEquipmentSlot`: Called when the item is unequipped from an equipment slot. That is to say, when its holder is unequipped from an equipment slot, or when it is unequipped from a holder that is currently in an equipment slot.
- `attachmentTick`: Called every tick while in a non-storage attachment slot.
- `attachmentStorageTick`: Called every tick while in a storage attachment slot.
- `mayRenderArmorModel`: Allows you to decide whether this attachment's armor model should render or not when the holder is worn.

To note:
- Since attachments are stored in their holder's NBT data, if any changes are made to the attachment item stack, the `AttachmentHolderItem#updateAttachment` method must be used so the updated stack is actually saved.
- It is not recommended to modify the attachment item stack from `onAttachmentUnequipFromEquipmentSlot`, as if this method is called when unequipping the holder, any changes made to the item stack will not be saved even if calling `AttachmentHolderItem#updateAttachment`, due to the fact that, by this point, the holder item stack has been copied elsewhere and the original, which you have access to, has been removed entirely from the inventory.
- In order for an attachment's armor model to render, the attachment must inherit from `ArmorItem`. Sounds self-explanatory, yet it is possible to define an armor model for a non-armor item with `IClientItemExtensions `, which, alone, will not cause the attachment's armor model to render alongside the holder's.