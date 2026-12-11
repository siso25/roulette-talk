# frozen_string_literal: true

source 'https://rubygems.org'
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

ruby '3.4.13'

gem 'bigdecimal'
gem 'bootsnap', require: false
gem 'cssbundling-rails'
gem 'drb'
gem 'jbuilder'
gem 'jsbundling-rails'
# https://github.com/rails/rails/issues/58685
gem 'json', '< 3'
gem 'meta-tags'
gem 'mutex_m'
gem 'pg'
gem 'puma'
gem 'rails', '7.2.3.2'
gem 'slim-rails'
gem 'sprockets-rails'
gem 'stimulus-rails'
gem 'turbo-rails'
gem 'tzinfo-data', platforms: %i[mingw mswin x64_mingw jruby]
gem 'view_component'

group :development, :test do
  gem 'debug', platforms: %i[mri mingw x64_mingw]
  gem 'factory_bot_rails'
  gem 'rspec-rails'
end

group :development do
  gem 'bullet'
  gem 'concurrent-ruby'
  gem 'dockerfile-rails', '>= 1.6'
  gem 'rubocop', require: false
  gem 'rubocop-fjord', require: false
  gem 'rubocop-performance', require: false
  gem 'rubocop-rails', require: false
  gem 'slim_lint'
  gem 'web-console'
end

group :test do
  # Chrome 158対応（teamcapybara/capybara#2865）。次のリリースが出たら外す
  gem 'capybara', github: 'teamcapybara/capybara', ref: '2171fc39b83c8711bd7d9db84785e729f4c5f466'
  gem 'selenium-webdriver'
end
