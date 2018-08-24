# Real-time Inventory Update

Add a new script to `Canvas` named `InventoryUI`

Create a method stub for `UpdateUI()`
```
void UpdateUI()
    {
        Debug.Log("Updating UI");
    }
```

Initialize the reference of `Inventory` and subscribe `UpdateUI()` to the callback so it is called every time it is invoked
```
Inventory inventory;
void Start () 
{
    inventory = Inventory.instance;
    inventory.onItemChangedCallBack += UpdateUI;
}
```

Create a new script `InventorySlot` on a slot with `using UnityEngine.UI;`

Create a method to add item to the slot and add an `Icon` to the component
```
public Image icon;
public Button removeButton
Item item;

public void AddItem(Item newItem)
{
    item = newItem;
    icon.sprite = item.icon;
    icon.enabled = true;
    removeButton.interactable = true;
}
```
And also a method to remove it
```
public void ClearSlot()
    {
        item = null;
        icon.sprite = null;
        icon.enabled = false;
        removeButton.interactable = false;
    }
```
Return to `InventoryUI` and create reference to the slots you just made.
```
public Transform itemsParent;
InventorySlot[] slots;
void Start () 
{
    ....
    slots = itemsParent.GetComponentsInChildren<InventorySlot>(); // make sure it's the plural one Component*S*
}
```
Drag `ItemsParent` into the field and finish up `UpdateUI()`
```
void UpdateUI()
{
    Debug.Log("Updating UI");
    // loop through all the slots
    for (int i = 0; i < slots.Length; i++)
    {
        // show the item
        if (i < inventory.items.Count)
        {
            slots[i].AddItem(inventory.items[i]);
        }
        else // empty slot
        {
            slots[i].ClearSlot();
        }
    }
}
```

# Removing Item
Create a new function in `InventorySlot`
```
public void OnRemoveButton()
{
    Inventory.instance.Remove(item);
}
```
Under `RemoveButton`, add an OnClick event, point it to `InventorySlot` and select `OnRemoveButton()`

# Using Item
Create a virtual function for `Item`
```
public virtual void Use()
{
    Debug.Log("Use " + name);
}
```

Also a function under `InventorySlot`
```
public void UseItem()
{
    if (item != null)
    {
        item.Use();
    }
}
```
Now create a onclick event for the `ItemButton` like before but with the `UseItem()` function

# Show and Hide Inventory
Add the follow function in the `Update` of `InventoryUI`
```
private void Update()
    {
        if (Input.GetButtonDown("Inventory"))
        {
            inventoryUI.SetActive(!inventoryUI.activeSelf);
        }
    }
```
Add the new key input by going to `Edit`->`Project Settings`->`Input` and increase the size by 1 and rename the new input to `Inventory`. Set the positive buttons accordingly

# Only Move when Clicking on Gound
add the following check in `PlayerController`'s `Update()`
```
if (EventSystem.current.IsPointerOverGameObject())
        return;
```