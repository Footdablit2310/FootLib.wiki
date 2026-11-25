# Getting Started

## Requirements

- Minecraft 1.21.1
- NeoForge
- FootLib as a dependency

## Creating the system

Create a `FootEasyRegisterSystem` instance in your mod constructor.

```java
public static final FootEasyRegisterSystem REG =
        new FootEasyRegisterSystem(MOD_ID, modEventBus, "Example Mod");
```

The arguments are:

| Argument | Description |
|---|---|
| `MOD_ID` | Your mod's namespace |
| `modEventBus` | Your mod event bus |
| `"Example Mod"` | Your mod's visual name |

The system automatically creates and registers its internal deferred registers with the event bus.

## Registering an item

Once the system has been created, you can use its item builder:

```java
public static final DeferredHolder<Item, Item> EXAMPLE_ITEM =
        REG.item("example_item",
                () -> new Item(new Item.Properties())
        ).register();
```

The name passed to `item()` becomes the item's registry name.

## Registering a block

Blocks use the same general pattern:

```java
public static final DeferredHolder<Block, Block> EXAMPLE_BLOCK =
        REG.block("example_block",
                () -> new Block(Block.Properties.of())
        ).register();
```

## What's next?

Continue to [Items and Blocks](Items-and-Blocks) to learn about creative tabs and automatic block item registration.