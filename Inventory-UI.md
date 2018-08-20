# Setup

Import the sprites into Unity

Set all their `Texture Type` to `Sprite (2D and UI)`

Set the placeholders `Max Size` to 64

# Panels and More Panels

Go to `Hierachy` and create an `UI->Panel` named `Inventory`

Switch to 2D mode, focus on the panel and scale it down a bit. Remove the `Image` component. Anchor to bottom-right

Create a child `ItemsParent` under that one. Drag the panel asset into the source image and set the alpha to 255.

Currently, the borders aren't set and transformations to the panel will distort the borders. Click on the panel asset and open up `Sprite Editor`. Set the borders to ~20 and on the `Panel` object, set the `Image Type` to sliced.

Create another child under `ItemsParent` named `InventorySlot`. Set the `Width` and `Height` to 64x64 and drag it to the top-left corner of the `Panel`. Set the respective `Source Image`, borders and `Image Type` as above. Additionally, in the slow asset, set the `Pixels Per Unit` to 200

Under `InventorySlot` create an `UI->Image`. Set the `Source Image` with asset and dimensions to 32x32

# Clicking on Slots

Select `InventorySlot` and create a `Button` component. Set `None` for `Navigation`

Create `Empty` under `InventorySlot` and set the dimensions to 60x60. Drag it up the hierarchy to be the same level as `InventorySlot`. Now drag `InventorySlot` to be the child of the newly created empty `GameObject`. Rename `InventorySlot` to  `ItemButton` and `GameObject` to `InventorySlot`.

Under `InventorySlot` create `UI->Image` named `RemoveButton`and set the appropriate `Source Image`. Set the dimensions to 22x22 and drag it to the top right of the slot. Also create a `Button` component with `None` for `Navigation`

Drag `InventorySlot` into the project tab to make it a prefab. Duplicate `InventorySlot` a few times.

For `ItemsParent` add a new component `Grid Layout Group` and set the `Cell Size` to match 60x60. Customize appropriate spacing and padding. Finally scale the `ItemsParent` to fit slots.

# Title Bar

Create another `Panel` under `Inventory` named `Title` with the panel asset and set 255 for alpha. Shrink and center to the top of `ItemsParent`

Create `UI->Text` under `Title` and center the text on `Title` with the content "Inventory". Customize text to liking

Select `Canvas` (parent of `Inventory`) and set the `UI Scale Mode` to `Scale With Screen Size` and slide `Match` all the way to `Height`

# Finishing Touches
Go into a `Icon` set the `Source Image` to `None` and disable the `Image` component.

Go to a `Remove Button`, uncheck `Interactible` in the `Button` component and set the alpha to 0 in `Disabled Color`.

Click on `InventorySlot` and apply to the prefab