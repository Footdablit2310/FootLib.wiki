# FootEasyRegisterSystem — Creative Tabs

> NeoForge 21.1.248 (Minecraft 1.21.1)

---

## Quick Start

Create one `FootEasyRegisterSystem` instance per mod. The constructor subscribes all internal `DeferredRegister`s to the mod event bus automatically.

```java
@Mod("mymod")
public class MyMod {
    public static final String MOD_ID = "mymod";
    
    // If you need static access, assign in the constructor
    public static FootEasyRegisterSystem REG;

    public MyMod(IEventBus modEventBus) {
        REG = new FootEasyRegisterSystem(MOD_ID, modEventBus, "My Mod");

        // 1. Register items
        var myItem = REG.item("my_item", () -> new Item(new Item.Properties())).build();

        // 2. Defer to custom tab BEFORE registering the tab
        REG.addToTab("main_tab", () -> new ItemStack(myItem.get()));

        // 3. Register the tab
        REG.registerCreativeTab(new TabConfig(
            "main_tab",
            Component.translatable("itemGroup.mymod.main_tab"),
            () -> new ItemStack(Items.DIAMOND),
            false, 0, List.of(), List.of(), null
        ));
    }
}
```

---

## Registering a Custom Creative Tab

### 1. Register your items first

```java
var myItem   = REG.item("my_item",   () -> new Item(new Item.Properties())).build();
var mySword  = REG.item("my_sword",  () -> new SwordItem(...)).build();
var myBlock  = REG.block("my_block", () -> new Block(...))
                    .withBlockItem()
                    .build();
```

### 2. Defer items to the tab

**Must be called BEFORE `registerCreativeTab()`.**

```java
REG.addToTab("main_tab", () -> new ItemStack(myItem.get()));
REG.addToTab("main_tab", () -> new ItemStack(mySword.get()));
REG.addToTab("main_tab", () -> new ItemStack(myBlock.get().asItem()));
```

### 3. Register the tab

```java
REG.registerCreativeTab(new TabConfig(
    "main_tab",                                           // registry name → mymod:main_tab
    Component.translatable("itemGroup.mymod.main_tab"),   // translation key
    () -> new ItemStack(Items.DIAMOND),                   // tab icon
    false,                                                // search bar enabled?
    0,                                                    // search bar width (if enabled)
    List.of(),                                            // tabs to place before
    List.of(),                                            // tabs to place after
    null                                                  // extra display generator (optional)
));
```

---

## Adding Items to Existing (Vanilla) Tabs

Order does **not** matter for existing tabs. Entries are applied during `BuildCreativeModeTabContentsEvent`.

```java
REG.addToExistingTab(
    CreativeModeTabs.BUILDING_BLOCKS,
    () -> new ItemStack(myBlock.get())
);

REG.addToExistingTab(
    CreativeModeTabs.COMBAT,
    () -> new ItemStack(mySword.get())
);
```

---

## TabConfig Reference

```java
public record TabConfig(
    String name,
    Component title,
    Supplier<ItemStack> icon,
    boolean searchBar,
    int searchBarWidth,
    List<ResourceLocation> beforeTabs,
    List<ResourceLocation> afterTabs,
    CreativeModeTab.DisplayItemsGenerator displayGenerator
)
```

| Field | Description |
|-------|-------------|
| `name` | Registry name. Final ID becomes `modid:name`. |
| `title` | `Component` shown at the top of the tab. Use `Component.translatable(...)` to enable auto-lang. |
| `icon` | `Supplier<ItemStack>` for the tab icon. |
| `searchBar` | Enables the creative search bar inside this tab. |
| `searchBarWidth` | Width of the search bar. Ignored if `searchBar` is `false`. |
| `beforeTabs` | List of `ResourceLocation`s this tab should appear **before**. |
| `afterTabs` | List of `ResourceLocation`s this tab should appear **after**. |
| `displayGenerator` | Optional `DisplayItemsGenerator` for extra items. Runs **before** deferred entries. |

---

## Order of Operations (Critical)

```
┌─────────────────────────────────────────────────────────────┐
│  1. Create FootEasyRegisterSystem (constructor)             │
│     → All DeferredRegisters subscribed to mod bus           │
├─────────────────────────────────────────────────────────────┤
│  2. Register items / blocks / etc.                          │
├─────────────────────────────────────────────────────────────┤
│  3. REG.addToTab("name", ...)   ← MUST be before step 4     │
├─────────────────────────────────────────────────────────────┤
│  4. REG.registerCreativeTab(new TabConfig("name", ...))     │
│     → Copies deferred entries immediately                   │
├─────────────────────────────────────────────────────────────┤
│  5. REG.addToExistingTab(...)   ← Order does not matter     │
└─────────────────────────────────────────────────────────────┘
```

> **Why?** `registerCreativeTab` reads from `customTabEntries` **once** at call time and stores the list in the registry lambda. Items added afterward are silently ignored.

---

## Auto-Language Generation

If `title` is a `TranslatableContents`, the system automatically populates the `creativeTabLang` map:

```java
Component.translatable("itemGroup.mymod.main_tab")
```

The translated value is set to:
- `visualName` (from the `FootEasyRegisterSystem` constructor) if non-blank.
- Otherwise, `SnakeToNormalCase(config.name())` — e.g. `main_tab` → `"Main Tab"`.

Retrieve the map during datagen:

```java
Map<String, String> tabLang = REG.getCreativeTabLang();
```

---

## Full Example

```java
@Mod("examplemod")
public class ExampleMod {
    public static final String MOD_ID = "examplemod";

    public static final FootEasyRegisterSystem REG = new FootEasyRegisterSystem(
        MOD_ID,
        FMLJavaModLoadingContext.get().getModEventBus(),
        "Example Mod"
    );

    public ExampleMod(IEventBus modEventBus) {
        // ── Items ─────────────────────────────────────────────
        var ruby      = REG.item("ruby",      () -> new Item(new Item.Properties())).build();
        var rubySword = REG.item("ruby_sword", () -> new SwordItem(...)).build();
        var rubyBlock = REG.block("ruby_block", () -> new Block(...))
                           .withBlockItem()
                           .build();

        // ── Custom Tab ────────────────────────────────────────
        REG.addToTab("ruby_stuff", () -> new ItemStack(ruby.get()));
        REG.addToTab("ruby_stuff", () -> new ItemStack(rubySword.get()));
        REG.addToTab("ruby_stuff", () -> new ItemStack(rubyBlock.get().asItem()));

        REG.registerCreativeTab(new TabConfig(
            "ruby_stuff",
            Component.translatable("itemGroup.examplemod.ruby_stuff"),
            () -> new ItemStack(ruby.get()),
            true,
            88,
            List.of(),
            List.of(CreativeModeTabs.SEARCH.location()),
            (params, output) -> {
                // Extra items added directly
                output.accept(new ItemStack(Items.DIAMOND));
            }
        ));

        // ── Existing Tabs ─────────────────────────────────────
        REG.addToExistingTab(CreativeModeTabs.INGREDIENTS, () -> new ItemStack(ruby.get()));
        REG.addToExistingTab(CreativeModeTabs.COMBAT,      () -> new ItemStack(rubySword.get()));
    }
}
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Tab is empty | `addToTab` called **after** `registerCreativeTab` | Move `addToTab` calls earlier |
| Tab does not appear | `DeferredRegister` not subscribed to bus | Ensure you passed the bus to the `FootEasyRegisterSystem` constructor |
| Items missing from vanilla tabs | Wrong `ResourceKey` | Use `CreativeModeTabs.*` constants, not raw strings |
| Translation missing | `title` is not translatable | Use `Component.translatable(...)` |
