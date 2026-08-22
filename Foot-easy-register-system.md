<h1>FootLib Datagen Integration</h1>
<p>Optional • Builder‑Driven • Zero‑Boilerplate</p>

<p>
FootLib’s Easy Register System (FER) provides a modern, optional, builder‑driven datagen system.
Nothing is generated unless the modder explicitly opts in.
</p>

<p>This page explains how to use:</p>
<ul>
  <li><code>.datagen()</code></li>
  <li><code>.recipe(...)</code></li>
  <li><code>.creativeTab()</code> and <code>.creativeTab(tab)</code></li>
  <li>Automatic naming (<code>SnakeToPascalCase</code>)</li>
  <li>How FER integrates with your existing datagen suite</li>
</ul>

<hr>

<h2>1. Enabling Datagen</h2>

<p>Every builder supports:</p>

<pre><code>.datagen()</code></pre>

<p>If you do not call <code>.datagen()</code>, no datagen is generated for that entry.</p>

<pre><code>item("copper_ingot", () -> new Item(new Item.Properties()))
    .datagen()
    .register();
</code></pre>

<p>This automatically registers:</p>
<ul>
  <li>item model</li>
  <li>language entry</li>
  <li>(if block) blockstate</li>
  <li>(if block) loot table</li>
  <li>(if fluid) bucket model</li>
</ul>

<p>All using the registry name converted via <code>SnakeToPascalCase</code>:</p>

<pre><code>copper_ingot → Copper Ingot
machine_casing → Machine Casing
bio_oil_bucket → Bio Oil Bucket
</code></pre>

<hr>

<h2>2. Adding Recipes</h2>

<p>Recipes are added with:</p>

<pre><code>.recipe(output -> { ... })</code></pre>

<p>This lambda receives a <code>RecipeOutput</code> and uses standard NeoForge recipe builders.</p>

<p><strong>Recipes only run if <code>.datagen()</code> is also used.</strong></p>

<h3>Example: Smelting Recipe</h3>

<pre><code>item("copper_ingot", () -> new Item(new Item.Properties()))
    .datagen()
    .recipe(output -> {
        SimpleCookingRecipeBuilder.smelting(
            Ingredient.of(Items.RAW_COPPER),
            ModItems.COPPER_INGOT.get(),
            0.7f,
            200
        ).save(output);
    })
    .register();
</code></pre>

<p>No JSON files are required. Your existing RecipeProvider will automatically output the recipe.</p>

<hr>

# FootEasyRegisterSystem — Creative Tabs

> NeoForge 21.1.248 (Minecraft 1.21.1)

---

## Quick Start

Create one `FootEasyRegisterSystem` instance per mod. The constructor subscribes all internal `DeferredRegister`s to the mod event bus automatically.

```java
@Mod("mymod")
public class MyMod {
    public static final String MOD_ID = "mymod";

    public static final FootEasyRegisterSystem REG = new FootEasyRegisterSystem(
        MOD_ID,
        FMLJavaModLoadingContext.get().getModEventBus(),
        "My Mod"   // visualName — used for auto-generated tab translations
    );

    public MyMod(IEventBus modEventBus) {
        // Your registration code goes here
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

<hr>

<h2>4. Full Example: Block with Datagen, Recipe, and Creative Tab</h2>

<pre><code>block("machine_casing", () -> new Block(BlockBehaviour.Properties.of()))
    .datagen()
    .creativeTab()
    .recipe(output -> {
        ShapedRecipeBuilder.shaped(RecipeCategory.MISC, ModBlocks.MACHINE_CASING.get())
            .pattern("III")
            .pattern("I I")
            .pattern("III")
            .define('I', Items.IRON_INGOT)
            .save(output);
    })
    .register();
</code></pre>

<p>This generates:</p>
<ul>
  <li><code>blockstates/machine_casing.json</code></li>
  <li><code>models/block/machine_casing.json</code></li>
  <li><code>models/item/machine_casing.json</code></li>
  <li><code>loot_tables/blocks/machine_casing.json</code></li>
  <li><code>recipes/machine_casing.json</code></li>
  <li>Language entry:
    <pre><code>"block.modid.machine_casing": "Machine Casing"</code></pre>
  </li>
  <li>Creative tab entry</li>
</ul>

<hr>

<h2>5. Fluid Example</h2>

<pre><code>fluid("bio_oil")
    .datagen()
    .creativeTab()
    .recipe(output -> {
        ShapelessRecipeBuilder.shapeless(RecipeCategory.MISC, ModFluids.BIO_OIL_BUCKET.get())
            .requires(Items.BUCKET)
            .requires(ModItems.BIO_MASS.get())
            .save(output);
    })
    .register();
</code></pre>

<p>This generates:</p>
<ul>
  <li>bucket model</li>
  <li>language entry</li>
  <li>recipe</li>
  <li>creative tab entry</li>
</ul>

<hr>

<h2>6. Automatic Naming (SnakeToPascalCase)</h2>

<p>FootLib automatically converts snake_case registry names into readable English names:</p>

<pre><code>copper_ingot → Copper Ingot
bio_oil_bucket → Bio Oil Bucket
machine_casing → Machine Casing
</code></pre>

<p>This is used for:</p>
<ul>
  <li>language entries</li>
  <li>creative tab fallback titles</li>
</ul>

<p>Modders can still override names manually in their own LanguageProvider.</p>

<hr>

<h2>7. Datagen Requirements Matrix</h2>

<table>
  <thead>
    <tr>
      <th>Feature</th>
      <th>Requires <code>.datagen()</code></th>
      <th>Requires <code>.recipe()</code></th>
      <th>Requires <code>.creativeTab()</code></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Item model</td>
      <td>Yes</td>
      <td>No</td>
      <td>No</td>
    </tr>
    <tr>
      <td>Blockstate</td>
      <td>Yes</td>
      <td>No</td>
      <td>No</td>
    </tr>
    <tr>
      <td>Loot table</td>
      <td>Yes</td>
      <td>No</td>
      <td>No</td>
    </tr>
    <tr>
      <td>Language entry</td>
      <td>Yes</td>
      <td>No</td>
      <td>No</td>
    </tr>
    <tr>
      <td>Recipe</td>
      <td>Yes</td>
      <td>Yes</td>
      <td>No</td>
    </tr>
    <tr>
      <td>Creative tab entry</td>
      <td>No</td>
      <td>No</td>
      <td>Yes</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>8. Required Imports</h2>

<p>Below is a complete list of imports commonly required when using FootLib’s datagen and recipe integration.</p>

<h3>8.1 Recipe Builders</h3>
<pre><code>import net.minecraft.data.recipes.RecipeOutput;
import net.minecraft.data.recipes.ShapedRecipeBuilder;
import net.minecraft.data.recipes.ShapelessRecipeBuilder;
import net.minecraft.data.recipes.SimpleCookingRecipeBuilder;
import net.minecraft.world.item.crafting.Ingredient;
import net.minecraft.data.recipes.RecipeCategory;
</code></pre>

<h3>8.2 Items, Blocks, Fluids</h3>
<pre><code>import net.minecraft.world.item.Item;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.item.Items;
import net.minecraft.world.level.block.Block;
import net.minecraft.world.level.block.Blocks;
import net.minecraft.world.level.block.LiquidBlock;
import net.minecraft.world.level.material.FlowingFluid;
</code></pre>

<h3>8.3 NeoForge Registry + DeferredHolder</h3>
<pre><code>import net.neoforged.neoforge.registries.DeferredHolder;
import net.neoforged.neoforge.registries.DeferredRegister;
</code></pre>

<h3>8.4 Creative Tabs</h3>
<pre><code>import net.minecraft.world.item.CreativeModeTab;
</code></pre>

<h3>8.5 Datagen Providers (if writing your own)</h3>
<pre><code>import net.minecraft.data.PackOutput;
import net.minecraft.data.loot.BlockLootSubProvider;
import net.minecraft.data.models.BlockStateProvider;
import net.minecraft.data.models.ItemModelProvider;
import net.minecraft.data.tags.BlockTagsProvider;
import net.minecraft.data.tags.ItemTagsProvider;
import net.minecraft.data.recipes.RecipeProvider;
</code></pre>

<h3>8.6 Language Provider</h3>
<pre><code>import net.minecraft.data.languages.LanguageProvider;
</code></pre>

<h3>8.7 Utility</h3>
<pre><code>import net.minecraft.resources.ResourceLocation;
import java.util.function.Consumer;
</code></pre>

<hr>

<h2>9. Summary</h2>

<p>FootLib’s datagen system is:</p>
<ul>
  <li>Optional</li>
  <li>Builder‑driven</li>
  <li>Zero‑boilerplate</li>
  <li>Fully integrated</li>
  <li>Creative‑tab aware</li>
  <li>Recipe‑aware</li>
  <li>Auto‑naming enabled</li>
</ul>

<p>Modders write one builder call, and FootLib handles the rest.</p>
