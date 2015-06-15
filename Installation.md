## Installation

Suggested that you have installed [Crystal](https://github.com/manastech/crystal) **0.7.2 or higher**.
```
git clone https://github.com/Codcore/Amethyst.git
```
Or add it to `Projectfile` of your Crystal project

```crystal
deps do
  github "Codcore/amethyst"
  github "spalger/crystal-mime"
end
```
You can play with examples of simple web-application written with Amethyst at [examples](https://github.com/Codcore/Amethyst/tree/master/examples) directory:
```
crystal deps
crystal examples/simple_application.cr
```