In this *How To*, wiki is covered how you can use siimple CSS framework on your Rails application.

## Requirements

* Ruby v2.0.0 or higher
* Sass v3.5.2 or higher

## Installation

Let's assume we have Rails 5.2 application and we want to use siimple with it.

```ruby
source 'https://rubygems.org'

gem 'rails', '~> 5.2.0'
# ...
gem 'siimple', '~> 3.0.0', git: 'https://github.com/BerkhanBerkdemir/siimple-rubygem.git'
```

After that run `bundle install`. Now the last touch. Add this `require` into `app/assets/stylesheets/application.css`

```scss
//= require siimple
```