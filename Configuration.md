## Default Configuration (config.toml)

    config_version = 6
    uuidupdated = true
    # Please do not change the config version unless you know what you are doing!
    
    # ---------------------------------------------------------------------------------------
    # Protection Stones Config
    # Block configs have been moved to the blocks folder.
    # To make new blocks, copy the default "block1.toml" and make another file (ex. "block2.toml")
    # Does your config look messy? It's probably because of gradual config updates. Consider using the default configs.
    # If you need the default configs again, you can get it from here: https://github.com/espidev/ProtectionStones/tree/master/src/main/resources
    # ---------------------------------------------------------------------------------------
    
    
    # Cooldown between placing protection blocks (in seconds). -1 to disable.
    placing_cooldown = -1
    
    # Set to true to not block server startup for loading the UUID cache.
    # /ps add and /ps remove will not work for offline players until the cache is finished loading.
    async_load_uuid_cache = false
    
    # Whether or not to allow regions to have identical names (from /ps name).
    # If this is set to true, players will have to use numbers after the name if they encounter duplicates.
    allow_duplicate_region_names = false
    
    # Time in seconds between /ps view attempts.
    # Can prevent lag from spamming the command.
    ps_view_cooldown = 20
    
    # Base command for protection stones (change if conflicting with other commands)
    base_command = "ps"
    
    # Aliases for the command
    aliases = [
        "pstone",
        "protectionstone",
        "protectionstones"
    ]

## Default Configuration (block1.toml)

    # Define your protection block below
    # Use block type from here: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
    type = "EMERALD_ORE"
    
    # Another way to refer to the protection stone
    # Can be used for /ps give and /ps get
    # Must be one word (no spaces)
    alias = "64"
    
    # Whether or not to restrict obtaining of the protection stone to only /ps get and /ps give and custom crafting recipes.
    # Other ways to obtain this block (ex. mining) will not work as a protection stone.
    # Useful to allow the protection block to only be obtained from a shop or command.
    # Set to "false" if you want to allow players to obtain a protection stone naturally
    restrict_obtaining = true
    
    # Enable or disable the use of this protection stone in specific worlds
    # "blacklist" mode prevents this protect block from being used in the worlds in "worlds"
    # "whitelist" mode allows this protect block to only be used in the worlds in "worlds"
    # Can override with protectionstones.admin permission
    world_list_type = "blacklist"
    worlds = [
        "exampleworld1",
        "exampleworld2"
    ]
    
    [region]
        # Minimum distance between claims (that aren't owned by the same owner), measured from the protection block to the edge of another region
        # You will probably have to change this between blocks, since the region sizes will be different
        # Set to -1 for no minimum, but will still check for overlapping regions
        distance_between_claims = -1
    
        # Protection radius of block
        # Set y_radius to -1 if you want it to protect from sky to bedrock. If this doesn't appear to work set it to 256.
        x_radius = 64
        y_radius = -1
        z_radius = 64
    
        # How many blocks to offset the default location of /ps home from the protection block
        home_x_offset = 0
        home_y_offset = 1
        home_z_offset = 0
    
        # Specify the default flags to be set when a new protected region is created.
        flags = [
            "pvp deny",
            "greeting &lEntering &b&l%player%'s &f&lprotected area",
            "farewell &lLeaving &b&l%player%'s &f&lprotected area",
            "greeting-title Entering &b%player%'s &fprotected area",
            "farewell-title Leaving &b%player%'s &fprotected area",
            "creeper-explosion deny",
        ]
    
        # List all the flags that can be set by region owners. Separate them with a comma, no space.
        allowed_flags = [
            "use",
            "pvp",
            "greeting",
            "greeting-title",
            "farewell",
            "farewell-title",
            "mob-spawning",
            "creeper-explosion",
        ]
    
        # Default priority type for this block type protection stone
        priority = 0
    
    [block_data]
        # Name given to protection block when obtained with /ps give or /ps get
        # Leave as '' for no name
        display_name = "&a&m<---&r&b 64x64 Protection Stone &r&a&m--->"
    
        # Lore given to protection block when obtained with /ps give or /ps get
        # Leave as [] for no lore
        lore = [
            "&6(⌐■_■)ノ♪ Nobody's going to touch my stuff!",
        ]
    
        # Add price when using /ps get
        # Must have compatible economy plugin (requires Vault, ie. Essentials)
        price = 0.0
    
        # Whether or not to allow crafting this item using a custom recipe
        # Useful to allow crafting the item when restrict_obtaining is set to true
        allow_craft_with_custom_recipe = false
        # Specify the custom crafting recipe below
        # You must fill the item spots with names from here: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
        # If you want air, you can just leave the spot as ""
        custom_recipe = [
            ["", "STONE", ""],
            ["STONE", "EMERALD", "STONE"],
            ["", "STONE", ""]
        ]
        # Amount of the protection item to give when crafted
        recipe_amount = 1
    
    [behaviour]
        # Hide protection stone right away when placed?
        auto_hide = false
    
        # Disable returning the block when removed/unclaimed?
        no_drop = false
    
        # Prevents piston pushing of the block. Recommended to keep as true.
        prevent_piston_push = true
    
        # Prevents the block from being destroyed when exploded.
        # Recommended to keep true to prevent players from exploiting more protection stones with /ps unhide (when the block is destroyed)
        prevent_explode = true
    
        # Destroys the protection stone region when block is exploded. Can be useful for PVP/Factions servers.
        # prevent_explode must be false for this to work.
        destroy_region_when_explode = false
    
        # Silk Touch: if true, ore-blocks that are also configured by ProtectionStones will disallow Silk Touch drops
        # This was the old behaviour to prevent natural obtaining of the protection stone.
        # Recommended to keep false if "Restrict Obtaining" (the new way) is true
        prevent_silk_touch = false
    
    [player]
        # Whether or not to prevent teleporting into a protected region if the player doesn't own it (except with ender pearl and chorus fruit)
        # Does not prevent entry, use the flag "entry deny" for preventing entry.
        # Bypass with protectionstones.tp.bypasstp
        prevent_teleport_in = false
    
        # Can't move for x seconds before teleporting with /ps home or /ps tp. Can be disabled with 0.
        # Option to teleport only if player stands still.
        # Can override with permission protectionstones.tp.bypasswait
        no_moving_when_tp_waiting = true
        tp_waiting_seconds = 0
    
        # Extra permission required to place this specific protection block (you still need protectionstones.create)
        # '' for no extra permission
        permission = ''
