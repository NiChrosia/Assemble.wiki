# Using Assemblies

(Note: if you don't already have an assembly, go to [Declaring Assemblies](./Declaring-Assemblies) or use one of the builtins at `Assemble.content.assemblyType.*`)

First, you need a block entity, but if you're using this library, you probably already have one. If not, head over to the Fabric [wiki page](https://fabricmc.net/wiki/tutorial:blockentity) and create one.

Actually using the assembly is pretty simple, and only involves a few lines of code:

```kt
open class ModBlockEntity(pos: BlockPos, state: BlockState) : BlockEntity([type], pos, state) {
  val inventory = [inventory] // can also be this, depending on whether you prefer to separate it
  val assemblyType = [assemblyType]

  fun tick(world: World, pos: BlockPos, state: BlockState) {
    val assembly = Assemble.matching(assemblyType).first()

    if (assembly.matches(inventory)) {
      assembly.craft(inventory)
    }
  }
}
```

And that's it for normal assemblies, whereas gradual assemblies are even simpler, due to the handling being contained with `GradualAssembly<C>.tick`.

```kt
open class ModBlockEntity(pos: BlockPos, state: BlockState) : BlockEntity([type], pos, state) {
  val inventory = [inventory] // can also be this, depending on whether you prefer to separate it
  val assemblyType = [assemblyType]

  fun tick(world: World, pos: BlockPos, state: BlockState) {
    val assembly = Assemble.matching(assemblyType).first()
    assembly.tick(inventory)
  }
}
```