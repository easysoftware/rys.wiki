This plugin allows you to define dependecies on external gems or ryses using bundler gemfile (with all possibilities) and not just .gemspec. For example

```
my_project
  `-- gems.rb
      |-- external_gem_1
      |   |-- lib
      |   `-- dependecies.rb
      `-- external_gem_2
          |-- lib
          `-- dependecies.rb
```

Normally you cannot use somethin like `gem 'rys', github: 'easysoftware/rys'` inside `external_gem_1.gemspec`,

You can do it with this plugin.

## Install

Add this line to your application's Gemfile or gems.rb.

Or follow [rys introduction](/easysoftware/rys/wiki).

```ruby
git_source(:github) {|name| "https://github.com/#{name}.git" }

plugin 'rys-bundler', github: 'easysoftware/rys-bundler', branch: 'master'
Plugin.hook('rys-gemfile', self)
```

And then execute:

```
bundle install
```

Bundle command will create `gems.dependencies.rb` at your application root. This file will contain all rys dependencies

## Usage

1. Dependencies are resolved for gems in group `rys`
2. Dependencies are defined in the file `dependecies.rb`

```ruby
group :rys do
  group :default do
    gem 'rys'
    gem 'easy_core'
  end

  group :development do
    gem 'tty'
  end

  group :test do
    gem 'rspec'
  end
end

```
