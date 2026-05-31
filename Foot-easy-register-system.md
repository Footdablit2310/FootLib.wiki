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
  <li>Automatic naming (<code>SnakeToCamelCase</code>)</li>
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

<p>All using the registry name converted via <code>SnakeToCamelCase</code>:</p>

<pre><code>copper_ingot → CopperIngot
machine_casing → MachineCasing
bio_oil_bucket → BioOilBucket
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

<h2>3. Creative Tab Integration</h2>

<p>FER supports two variants.</p>

<h3>3.1 Use FER’s active creative tab</h3>

<pre><code>.creativeTab()</code></pre>

<p>This requires a FER creative tab to exist. If none exists, an error is thrown.</p>

<h3>3.2 Use a specific vanilla tab</h3>

<pre><code>.creativeTab(CreativeModeTab.TOOLS_AND_UTILITIES)</code></pre>

<p>This always works and does not depend on FER’s tab system.</p>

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
    <pre><code>"block.modid.machine_casing": "MachineCasing"</code></pre>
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

<h2>6. Automatic Naming (SnakeToCamelCase)</h2>

<p>FootLib automatically converts snake_case registry names into readable English names:</p>

<pre><code>copper_ingot → CopperIngot
bio_oil_bucket → BioOilBucket
machine_casing → MachineCasing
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

<h2>8. Summary</h2>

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
