This page documents how to use groovy with HBM: Nuclear Tech Mod CE

## Hazard system

### Applying hazards 
Use HazardSystem.register() to assign hazards. It takes the target (item, itemstack, resource location, or oredict string) and a hazard definition.

* Item / ResourceLocation → applies hazard to that item.
* ItemStack → also matches metadata.
* String → treated as an oredict entry, applies hazard to all matching items.

```
import com.hbm.hazard.*;
// Applies 0.25 rad to item_soap
HazardSystem.register(item('cfm:item_soap'),HazardRegistry.makeData(HazardRegistry.RADIATION, 0.25f));
```
Multiple hazards can be specified per item using addEntry method. 

```
import com.hbm.hazard.*;
// Apply 5.0 digamma radiation to every item with ingotSteel oredict
HazardSystem.register("ingotSteel", HazardRegistry.makeData(HazardRegistry.DIGAMMA, 5f));
//Applies 0.25 RAD and hydroactive effect to oneprobe's probe item
HazardSystem.register(new ResourceLocation("theoneprobe", "probe"), HazardRegistry.makeData(HazardRegistry.RADIATION, 0.25f).addEntry(HazardRegistry.HYDROACTIVE, 3f));
```
Available effects:

* RADIATION
* CONTAMINATING 
* DIGAMMA 
* HOT 
* BLINDING 
* ASBESTOS 
* COAL 
* HYDROACTIVE 
* EXPLOSIVE

## Dangerous drop effect

Dangerous drop effect is quite different, it requires a custom payload to be attached.
```
import com.hbm.hazard.*
// Example: make demon core close and drop a screwdriver whenever it hits the ground
HazardSystem.register(
    demon_core_open,
    makeData().addEntry(new HazardTypeDangerousDrop({ item, level ->
        if (item.onGround) {
            item.setItem(new ItemStack(ModItems.demon_core_closed))
            item.world.spawnEntity(new EntityItem(
                item.world, item.posX, item.posY, item.posZ,
                new ItemStack(ModItems.screwdriver)
            ))
        }
    }))
)
```
