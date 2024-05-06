For coding conventions, the official [GDScript style guide](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html) should be referred to.

File and folder names should be `snake_case`. Node names should be `PascalCase`.

The project is organized as such:
* `addons/`: engine plugins
* `common/`: general resources without ownership, like fonts or shader scripts
* `components/`: logical or visual pieces for building
* `content/`: data that makes up the game
* `dev/`: features only intended to be used for development or debugging
* `entities/`: constructions that stand on their own
* `global/`: Autoloads and static scripts
* `screens/`: UI scenes, either menus or overlays