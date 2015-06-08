## Usage
To start using Amethyst, require it in your project code
```crystal
require "amethyst"
```
If you want to load Amethyst into a global namespace to be able not to prepend classes with name of modules they are in (for example, ```Base::Controller```), you can load all modules into global namespace next way:
```crystal
require "amethyst/all"
```
From that moment, you can type ```App.new``` instead of ```Base::App.new```, ```Controller``` instead ```Base::Controller```, etc.)

Here are list of Amethyst submodules:

* ```Amethyst::Base```
* ```Amethyst::Dispatch```
* ```Amethyst::Http```
* ```Amethyst::Middleware```
* ```Amethyst::Support```