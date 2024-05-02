For coding conventions, the official [GDScript style guide](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html) should be referred to.

File and folder names should be `snake_case`. Node names should be `PascalCase`.

The project is organized as such:
* `addons/`: engine plugins
* `common/`: general resources without ownership, like fonts or shader scripts
* `components/`: logical or visual pieces for building
* `data/`: Resource files and their corresponding scripts if custom
* `dev/`: features only intended to be used for development or debugging
* `entities/`: constructions that stand on their own
* `global/`: Autoloads and static scripts
* `levels/`: scenes that make up the game
* `screens/`: UI scenes, either menus or overlays