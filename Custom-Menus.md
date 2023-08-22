The main feature of Cumulus is allowing the registration of custom menus, through setting up a registry with
```
    public static final DeferredRegister<Menu> MENUS = DeferredRegister.create(Cumulus.MENU_REGISTRY_KEY, ExampleMod.MODID);
    public static final Supplier<IForgeRegistry<Menu>> MENU_REGISTRY = MENUS.makeRegistry(RegistryBuilder::new);
```

## Default Menus
By default, Cumulus registers one menu:
- `cumulus_menus:minecraft`

## Options
The available options for custom menus are:
- `ResourceLocation icon` - *Icon to display in the menu selection screen.*
- `Component name` - *Name to display in the menu selection screen.*
- `TitleScreen screen` - *Screen displayed by this menu.*
- `BooleanSupplier condition` - *Conditions for displaying this menu.*
- `Menu.Properties properties` - *Optional menu properties.*
   - `apply(Runnable apply)` - *Code to run when this menu is applied.*
   - `music(Music music)` - *Music to play in this menu.*
   - `background(Menu.Properties.Background background)` - *Optional dirt background replacement properties.*
      - `regularBackground(ResourceLocation regularBackground)` - *Regular dirt background.*
      - `darkBackground(ResourceLocation darkBackground)` - *Lighter dirt background.*
      - `headerSeparator(ResourceLocation headerSeparator)` - *Dirt header separator.*
      - `footerSeparator(ResourceLocation footerSeparator)` - *Dirt footer separator.*
      - `tabButton(ResourceLocation tabButton)` - *Dirt tab button*