To download/copy/symlink all rys dependecies into your project directory.

This command works only if you generated redmine plugin via `rys:redmine:plugin`. See [rys introduction](/easysoftware/rys/wiki).

`bundle rys build`
- Clone or symlink rys into plugins/PLUGIN_NAME/local
- Clone for remote gems
- Symlink for local gems

`bundle rys build --deployment`
- Clone or copy rys into plugins/PLUGIN_NAME/gems

`bundle rys build --revert`
- Revert

`bundle rys build --deployment --revert`
- Revert
