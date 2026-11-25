# Block Entities

FootEasyRegister provides a builder for registering block entity types.

A block entity type needs to know which blocks it can be attached to. You provide those blocks using `validBlock()` or `validBlocks()`.

## Basic registration

```java
public static final DeferredHolder<BlockEntityType<?>, BlockEntityType<ExampleBlockEntity>> EXAMPLE_BLOCK_ENTITY =
        REG.blockEntity("example_block_entity",
                ExampleBlockEntity::new
        )
        .validBlock(() -> EXAMPLE_BLOCK)
        .register();
```

Replace `ExampleBlockEntity` and `EXAMPLE_BLOCK` with your own block entity class and registered block.

## Supporting multiple blocks

If the same block entity class is used by multiple blocks, use `validBlocks()`:

```java
public static final DeferredHolder<BlockEntityType<?>, BlockEntityType<ExampleBlockEntity>> EXAMPLE_BLOCK_ENTITY =
        REG.blockEntity("example_block_entity",
                ExampleBlockEntity::new
        )
        .validBlocks(
                () -> EXAMPLE_BLOCK,
                () -> EXAMPLE_BLOCK_2
        )
        .register();
```

You can also call `validBlock()` multiple times if you prefer adding blocks individually.

## Builder methods

| Method | Description |
|---|---|
| `validBlock(Supplier<? extends Block>)` | Adds one valid block. |
| `validBlocks(Supplier<? extends Block>... blocks)` | Adds multiple valid blocks. |
| `register()` | Registers the block entity type. |

## Important

- You must provide at least one valid block.
- Calling `register()` without any valid blocks throws an `IllegalStateException`.
- The supplied blocks determine which blocks can use this block entity type.

## Next

Continue to [Fluids](Fluids) to learn about registering fluids with FootEasyRegister.
