New plugin system/platform for Redmine, EasyRedmine and EasyProject.

New plugins are defined as gem using [rails engine](https://guides.rubyonrails.org/engines.html) system. It coexist with current solutions without any problem.

Platform is consist of

- [rys](https://github.com/easysoftware/rys)
  - Feature toggler
  - Patch manager
  - Generators
- [rys-bundler](https://github.com/easysoftware/rys-bundler)
  - Dependencies resolver
  - You can add dependency via gem file (not possible on regular gemspec)
  - Its bundler plugin
- [ryspec](https://github.com/easysoftware/ryspec)
  - Testing ryses
- [rys_management](https://github.com/easysoftware/rys_management)
  - Rys configuration and management

## Install

1. Add to your gem file (Gemfile, Gemfile.local, gems.rb, ...)

```ruby
git_source(:github) {|name| "https://github.com/#{name}.git" }

group :default, :rys do
  gem 'rys', github: 'easysoftware/rys', branch: 'master'
end
```

2. Install it

```bash
bundle install
```

3. Add additionals

This will generate a new Redmine plugin (plugins/NAME) contains basic plugins (rys-bundler, ryspec, ...) and generate skeleton for adding more ryses (plugins/NAME/Gemfile),.  

```bash
rails generate rys:redmine:plugin NAME
```

4. Generate rys

Generate rys with name NAME and follow instruction.

```bash
rails generate rys:plugin NAME
```

5. Thats it

Rys platform is installed and ready.

Please continue reading with

- [Rails engines guides](https://guides.rubyonrails.org/engines.html)
- [Rails plugin initializations](https://guides.rubyonrails.org/configuring.html#initialization-events)
