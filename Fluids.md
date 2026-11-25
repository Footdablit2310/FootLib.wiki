# Fluids

FootEasyRegister provides a fluid builder that registers a fluid type, source fluid, and flowing fluid together.

You can also use it to register a bucket item and a fluid block.

## Basic registration

A fluid registration needs three things:

- A `FluidType`
- A source fluid
- A flowing fluid

You can provide these individually with `type()`, `source()`, and `flowing()`.

```java
public static final var EXAMPLE_FLUID =
        REG.<BaseFlowingFluid.Source, BaseFlowingFluid.Flowing>fluid("example_fluid")
        .type(EXAMPLE_FLUID_TYPE)
        .source(EXAMPLE_FLUID_SOURCE)
        .flowing(EXAMPLE_FLUID_FLOWING)
        .register();
```

The example suppliers above (`EXAMPLE_FLUID_TYPE`, `EXAMPLE_FLUID_SOURCE`, and `EXAMPLE_FLUID_FLOWING`) represent your own fluid implementations and property setup.

## Creating a fluid from properties

For a standard `BaseFlowingFluid`, you can use `createFromProperties()` instead of supplying the type, source, and flowing fluid separately.

```java
public static final var EXAMPLE_FLUID =
        REG.<BaseFlowingFluid.Source, BaseFlowingFluid.Flowing>fluid("example_fluid")
        .createFromProperties(FLUID_PROPERTIES)
        .register();
```

`FLUID_PROPERTIES` is a `FERFluidBuilder.FluidProperties` record containing:

- `FluidType.Properties`
- Source `BaseFlowingFluid.Properties`
- Flowing `BaseFlowingFluid.Properties`

If the source and flowing fluids use the same properties, use the helper:

```java
public static final FERFluidBuilder.FluidProperties FLUID_PROPERTIES =
        FERFluidBuilder.FluidProperties.createPropertySimple(
                FLUID_TYPE_PROPERTIES,
                FLUID_PROPERTIES
        );
```

If they need different properties, construct `FluidProperties` directly:

```java
new FERFluidBuilder.FluidProperties(
        FLUID_TYPE_PROPERTIES,
        SOURCE_PROPERTIES,
        FLOWING_PROPERTIES
);
```

## Registering a bucket

Use `bucketItem()` to let FootEasyRegister create a bucket item automatically.

```java
public static final var EXAMPLE_FLUID =
        REG.<BaseFlowingFluid.Source, BaseFlowingFluid.Flowing>fluid("example_fluid")
        .createFromProperties(FLUID_PROPERTIES)
        .bucketItem()
        .register();
```

The generated bucket uses the source fluid and is registered with the name `example_fluid_bucket`.

You can also provide your own registered bucket using `customBucketItem()`.

## Registering a fluid block

Use `setFluidBlock()` to let FootEasyRegister create a `LiquidBlock` automatically.

```java
public static final var EXAMPLE_FLUID =
        REG.<BaseFlowingFluid.Source, BaseFlowingFluid.Flowing>fluid("example_fluid")
        .createFromProperties(FLUID_PROPERTIES)
        .setFluidBlock()
        .register();
```

The generated block uses the registry name `example_fluid_fluid_block`.

You can provide your own registered fluid block with `setCustomFluidBlock()`.

## Creative tabs

Fluids can be added to a custom FootEasyRegister tab with `creativeTab()`:

```java
public static final var EXAMPLE_FLUID =
        REG.<BaseFlowingFluid.Source, BaseFlowingFluid.Flowing>fluid("example_fluid")
        .createFromProperties(FLUID_PROPERTIES)
        .bucketItem()
        .setFluidBlock()
        .creativeTab("example_tab", null)
        .register();
```

The second argument is a `FERFluidCreativeTabConfig`. Passing `null` uses the default configuration.

The default configuration is:

```java
new FERFluidBuilder.FERFluidCreativeTabConfig(true, false)
```

This adds the bucket to the tab but not the fluid block.

To add both, use:

```java
new FERFluidBuilder.FERFluidCreativeTabConfig(true, true)
```

You can also add fluid entries to an existing creative tab using `customCreativeTab()`:

```java
.customCreativeTab(CreativeModeTabs.INGREDIENTS, null)
```

Make sure the bucket or fluid block is enabled and registered if your creative tab configuration attempts to add it.

## Registration result

`register()` returns a `FluidRegistration` record containing holders for:

| Field | Description |
|---|---|
| `source()` | Source fluid holder |
| `flowing()` | Flowing fluid holder |
| `bucket()` | Bucket item holder, if registered |
| `block()` | Fluid block holder, if registered |
| `type()` | Fluid type holder |

The record also provides:

```java
createDefaultBaseFlowingFluidProperty()
```

This creates a `BaseFlowingFluid.Properties` using the registered type, source, and flowing fluid.

## Builder methods

| Method | Description |
|---|---|
| `type(Supplier<FluidType>)` | Supplies the fluid type. |
| `source(Supplier<S>)` | Supplies the source fluid. |
| `flowing(Supplier<F>)` | Supplies the flowing fluid. |
| `createFromProperties(FluidProperties)` | Creates a standard source and flowing fluid from properties. |
| `bucketItem()` | Registers an automatic bucket item. |
| `customBucketItem(...)` | Uses an existing bucket item holder. |
| `setFluidBlock()` | Registers an automatic liquid block. |
| `setCustomFluidBlock(...)` | Uses an existing liquid block holder. |
| `creativeTab(String, FERFluidCreativeTabConfig)` | Adds configured fluid entries to a custom tab. |
| `customCreativeTab(ResourceKey<CreativeModeTab>, FERFluidCreativeTabConfig)` | Adds configured fluid entries to an existing tab. |
| `register()` | Registers the fluid and returns its registration record. |

## Important

- The fluid type, source, and flowing fluid suppliers must be provided, either individually or through `createFromProperties()`.
- Bucket items and fluid blocks are optional.
- The default creative tab configuration adds the bucket, not the fluid block.
- Only enable bucket or block entries in the creative tab configuration if the corresponding item or block has been registered.

## Next

Continue to [Menus and Screens](Menus-and-Screens) to learn about registering menus and linking them to screens.
