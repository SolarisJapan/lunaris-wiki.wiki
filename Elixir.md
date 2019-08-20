# Best Practice and conventions in Elixir

Even though Elixir covers many code style conventions in the [integrated formatter](https://hexdocs.pm/mix/master/Mix.Tasks.Format.html), there are some cases where the best practice or convention is not immediately obvious. In this wiki we will link to existing resources if possible and only add more information if there are any Lunaris specific conventions.

Some topics might be strongly opinionated, so take everything with a grain of salt and apply common sense before blindly following any advice you find in this wiki or online.

## Code Style

* [mix format](https://hexdocs.pm/mix/master/Mix.Tasks.Format.html)
* [community curated style guide](https://github.com/christopheradams/elixir_style_guide)

### Atom and the Elixir formatter

If you are using [atom](https://atom.io/), I strongly recommend the [atom elixir formatter](https://atom.io/packages/atom-elixir-formatter) package with the `format on save` option set to `Only if projects includes a .formatter file in its root` (to prevent breaking in projects without a `.formatter` file). The formatter file for phoenix looks like this

```elixir
# .formatter.exs

[
  import_deps: [:ecto, :phoenix],
  inputs: ["*.{ex,exs}", "priv/*/seeds.exs", "{config,lib,test}/**/*.{ex,exs}"],
  subdirectories: ["priv/*/migrations"]
]
```

and should be included automatically when you create a new phoenix project with `mix phx.new`.

The formatter file for a regular mix project is even simpler

```elixir
# formatter.exs

[
  inputs: ["mix.exs", "{config,lib,test}/**/*.{ex,exs}"]
]
```

## Testing

A 100% test coverage is usually more decremental than useful in my opinion (especially in phoenix projects where we have many modules only using macros / functions from dependencies which are tested in their respective projects).

* [elixir school: Testing](https://elixirschool.com/en/lessons/basics/testing/)
* [Jose Valim on mocking vs mocks](http://blog.plataformatec.com.br/2015/10/mocks-and-explicit-contracts/)
* [Mox, a library to create mocks for predefined behaviours](https://github.com/plataformatec/mox)
* [Testing in Phoenix](https://hexdocs.pm/phoenix/testing.html)
* [Testing in this Wiki](/SolarisJapan/lunaris-wiki/wiki/Elixir-Testing)
* [Test Factories in this Wiki](/SolarisJapan/lunaris-wiki/wiki/Elixir-Test-Factories)
