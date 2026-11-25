<div><div><div><div><div><div><div><div><div><h1><span><strong>Items and Blocks</strong></span></h1><p><span>This page covers registering items and blocks using </span><code><span>FootEasyRegisterSystem</span></code><span>.</span></p><p><span>Both use builder methods, allowing you to configure certain properties before calling </span><code><span>register()</span></code><span>.</span></p><h2><span><strong>Items</strong></span></h2><p><span>Use </span><code><span>REG.item()</span></code><span> to create an item builder.</span></p><h3><span><strong>Basic item</strong></span></h3><div><div><pre dir="ltr"><code>public static final DeferredHolder&lt;Item, Item&gt; EXAMPLE_ITEM =
        REG.item("example_item",
                () -&gt; new Item(new Item.Properties())
        ).register();</code></pre></div></div><p><span>The first argument is the registry name. The supplier creates the item.</span></p><h3><span><strong>Adding an item to a creative tab</strong></span></h3><p><span>Use </span><code><span>.creativeTab()</span></code><span> before </span><code><span>.register()</span></code><span>.</span></p><p><span>For a custom tab registered through the same </span><code><span>FootEasyRegisterSystem</span></code><span>, pass its registration name:</span></p><div><div><pre dir="ltr"><code>public static final DeferredHolder&lt;Item, Item&gt; EXAMPLE_ITEM =
        REG.item("example_item",
                () -&gt; new Item(new Item.Properties())
        )
        .creativeTab("example_tab")
        .register();</code></pre></div></div><p><span>To add an item to an existing tab, pass its </span><code><span>ResourceKey&lt;CreativeModeTab&gt;</span></code><span> instead:</span></p><div><div><pre dir="ltr"><code>REG.item("example_item",
        () -&gt; new Item(new Item.Properties())
)
.creativeTab(CreativeModeTabs.INGREDIENTS)
.register();</code></pre></div></div><p><span>The item is added when the creative tab contents are built.</span></p><h2><span><strong>Blocks</strong></span></h2><p><span>Use </span><code><span>REG.block()</span></code><span> to create a block builder.</span></p><h3><span><strong>Basic block</strong></span></h3><div><div><pre dir="ltr"><code>public static final DeferredHolder&lt;Block, Block&gt; EXAMPLE_BLOCK =
        REG.block("example_block",
                () -&gt; new Block(Block.Properties.of())
        ).register();</code></pre></div></div><p><span>This registers the block itself. It does </span><span><span><strong>not</strong></span></span><span> automatically create a corresponding </span><code><span>BlockItem</span></code><span>.</span></p><h3><span><strong>Creating a simple block item</strong></span></h3><p><span>Use </span><code><span>.simpleItem()</span></code><span> to automatically register a </span><code><span>BlockItem</span></code><span> with the same registry name as the block.</span></p><div><div><pre dir="ltr"><code>public static final DeferredHolder&lt;Block, Block&gt; EXAMPLE_BLOCK =
        REG.block("example_block",
                () -&gt; new Block(Block.Properties.of())
        )
        .simpleItem()
        .register();</code></pre></div></div><p><span>This registers:</span></p><ul><li><div><div><p><span>The block as </span><code><span>example_block</span></code></p></div></div></li><li><div><div><p><span>The block item as </span><code><span>example_block</span></code></p></div></div></li></ul><p><span>The generated block item uses a new </span><code><span>Item.Properties()</span></code><span> instance.</span></p><h3><span><strong>Adding a block to a creative tab</strong></span></h3><p><span>Blocks support the same </span><code><span>.creativeTab()</span></code><span> overloads as items.</span></p><div><div><pre dir="ltr"><code>REG.block("example_block",
        () -&gt; new Block(Block.Properties.of())
)
.simpleItem()
.creativeTab("example_tab")
.register();</code></pre></div></div><p><span>You can also target an existing tab:</span></p><div><div><pre dir="ltr"><code>REG.block("example_block",
        () -&gt; new Block(Block.Properties.of())
)
.simpleItem()
.creativeTab(CreativeModeTabs.BUILDING_BLOCKS)
.register();</code></pre></div></div><p><span>When </span><code><span>.simpleItem()</span></code><span> is enabled, the creative tab entry is the block item. Otherwise, the builder adds the block itself.</span></p><h2><span><strong>Builder methods</strong></span></h2><div><div>
Method | Purpose
-- | --
creativeTab(String) | Adds the entry to a custom tab registered through this system
creativeTab(ResourceKey<CreativeModeTab>) | Adds the entry to an existing tab
simpleItem() | Available on block builders; creates a BlockItem
register() | Registers the entry and returns its DeferredHolder

</div></div><h2><span><strong>Important: registration order for custom tabs</strong></span></h2><p><span>When adding entries to a custom tab, register the entries </span><span><span><strong>before</strong></span></span><span> registering the tab itself.</span></p><div><div><pre dir="ltr"><code>// Register entries first
REG.item("example_item",
        () -&gt; new Item(new Item.Properties())
)
.creativeTab("example_tab")
.register();

// Register the custom tab afterwards
REG.registerCreativeTab(tabConfig);</code></pre></div></div><p><span>This is important because </span><code><span>FootEasyRegisterSystem</span></code><span> collects custom-tab entries by tab name when </span><code><span>registerCreativeTab()</span></code><span> is called.</span></p><h2><span><strong>Notes</strong></span></h2><ul><li><div><div><p><span>Registry names should be unique within your mod's namespace.</span></p></div></div></li><li><div><div><p><code><span>.simpleItem()</span></code><span> is optional.</span></p></div></div></li><li><div><div><p><span>Registering a block without </span><code><span>.simpleItem()</span></code><span> does not create an item automatically.</span></p></div></div></li><li><div><div><p><span>Custom tab entries must be added before </span><code><span>registerCreativeTab()</span></code><span> is called.</span></p></div></div></li><li><div><div><p><span>Existing tab entries are applied through NeoForge's creative tab contents event.</span></p></div></div></li></ul><p><span>For more details about creating custom tabs and configuring their icons and contents, see </span><span>Creative Tabs</span><span>.</span></p></div></div></div><div></div></div></div></div></div><span></span></div></div><div><div></div></div>