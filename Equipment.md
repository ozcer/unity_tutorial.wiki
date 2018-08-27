Create a new scriptable object `Equipment` and add the following line to the top of the class to allow creation via the `Create` menu. Create a enum class for the equipment slots in the same file. Then declare the 3 public variables we need
```
[CreateAssetMenu(fileName = "New Equipment", menuName = "Inventory/Equipment")]
public class Equipment : Item {
    public EquipmentSlot equipSlot;
    public int armorModifier;
    public int damageModifer;
}
public enum EquipmentSlot {
    Head, Chest, Legs, Weapon, Shield, Feet
}
```
Under `GameManager` create a new component `EquipmentManager` and make it a singleton like `Inventory`
```
public class EquipmentManager : MonoBehaviour {

    #region Singleton
    public static EquipmentManager instance;

    private void Awake()
    {
        if (instance != null)
        {
            Debug.LogWarning("MORE THAN ONE INSTANCE OF EquipmentManager FOUND");
            return;
        }
        instance = this;
    }

    #endregion
...
```

Keep track of currently equipped items
```
Equipment[] currentEquipment;
private void Start()
{
    // number of slots and make array based on count
    int numSlots = System.Enum.GetNames(typeof(EquipmentSlot)).Length;
    currentEquipment = new Equipment[numSlots];
}
```
Override the `Use()` in `Equipment`
```
public override void Use()
{
    base.Use();
    // Equip the item
    EquipmentManager.instance.Equip(this);
    // Remove from inv
    Inventory.instance.Remove(this);
}
```

# OnEquipmentChanged Callback
put this at the start of the class
```
public delegate void OnEquipmentChanged(Equipment newItem, Equipment oldItem);
public OnEquipmentChanged onEquipmentChanged;
````
And insert the callback when a `Equipment` is equipped or unequipped
```
public void Equip(Equipment newItem)
{
    int slotIndex = (int)newItem.equipSlot;
    Equipment oldItem = currentEquipment[slotIndex];
    if (currentEquipment[slotIndex] != null)
    {
        inventory.Add(oldItem);
    }
    if (onEquipmentChanged != null)
    {
        onEquipmentChanged.Invoke(newItem, oldItem);
    }
        currentEquipment[slotIndex] = newItem;
}

public void Unequip(int slotIndex)
{
    if (currentEquipment[slotIndex] != null)
    {
        Equipment oldItem = currentEquipment[slotIndex];
        inventory.Add(oldItem);
        currentEquipment[slotIndex] = null;
        if (onEquipmentChanged != null)
        {
            onEquipmentChanged.Invoke(null, oldItem);
        }
    }
}
```