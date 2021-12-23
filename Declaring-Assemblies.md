# Declaring Assemblies

The core logic for creating recipes is done via `Assembly<C>`, a replacement for vanilla's `Recipe<C>` class that is restricted to items.

The unique part about assemblies is that most of the crafting element is done for you, using input & output `AssemblySlot`s. The input, as you would expect, consumes objects, and the output produces. They also have match functions to determine whether the assembly is valid for the given `container`.

## Assembly Example

For this example, I'll be using the `ItemMergingAssembly`, which exists in the library code as well. The code for it is as listed:

```kt
open class ItemMergingAssembly<C : Inventory> @JvmOverloads constructor(
    id: Identifier,
    val first: Ingredient,
    val second: Ingredient,
    val result: ItemStack,
    val slots: List<Int> = listOf(0, 1, 2)
) : Assembly<C>(
    id,
    listOf(
        ItemInputSlot(slots[0], first),
        ItemInputSlot(slots[1], second)
    ),
    listOf(
        ItemOutputSlot(slots[2], result)
    )
)
```

The `id` element is required to distinguish between assemblies of the same type.

The `first` and `second` arguments are required to produce `ItemInputSlots` that will consume the given ingredient when crafting.

The `result` argument is used to create an `ItemOutputSlot` that produces the given stack.

The `slots` parameter is optional but is used to designate the slots of the given arguments in the order declared, respectively. The `@JvmOverloads` on the constructor creates an overload with the default parameter for Java users. (Note: Java is discouraged, due to the *heavy* usage of Kotlin features in this library.)

Overall, those arguments form the assembly that can merge items.

### Types

However, a type is needed for identification & serialization, allowing for writing JSON assemblies.

An example of the type of an `ItemMergingAssembly` is as below:

```kt
open class ItemMergingType<C : Inventory> @JvmOverloads constructor(
    id: Identifier, 
    val slots: List<Int> = listOf(0, 1, 2)
) : AssemblyType<C, ItemMergingAssembly<C>>(id) {
    override fun deserialize(id: Identifier, json: JsonObject): ItemMergingAssembly<C> {
        val first = json["first"].asJsonObject.asIngredient
        val second = json["second"].asJsonObject.asIngredient
        val result = json["result"].asJsonObject.asItemStack

        return ItemMergingAssembly(id, first, second, result, slots)
    }

    override fun pack(packet: PacketByteBuf, assembly: ItemMergingAssembly<C>) {
        packet.writeIngredient(assembly.first)
        packet.writeIngredient(assembly.second)
        packet.writeItemStack(assembly.result)
    }

    override fun unpack(id: Identifier, packet: PacketByteBuf): ItemMergingAssembly<C> {
        val first = packet.readIngredient()
        val second = packet.readIngredient()
        val result = packet.readItemStack()

        return ItemMergingAssembly(id, first, second, result, slots)
    }
}
```

Note the `slots` argument in the type, as opposed to (de)serializing it. This is due to the fact that all assemblies will have the same inventory type, and as such, the slots are static.

The `id` argument is used to allow designation of a pre-existing type from JSON like
```json
"type": "assemble:test"
```

The remaining arguments are used to:
1. Deserialize the content from an assembly JSON file. The `id` is automatically provided.
2. Pack & unpack assembly contents from a packet.

Note the extension properties & functions. These are used to make (de)serialization significantly easier, but unfortunately doesn't work particularly well with Java:
```java
Ingredient first = JsonKt.getAsIngredient(json, json.get("first").getAsJsonObject());
```
