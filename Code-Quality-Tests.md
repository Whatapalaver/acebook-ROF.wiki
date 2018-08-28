These have been added as dependencies in the gemfile. Run `bundle install`.

## Rubocop  
[rubocop github](https://github.com/rubocop-hq/rubocop)  
Run `rubocop` in project route  
Rubocop is a Ruby static code analyzer and code formatter, it like conistency!  
You can auto correct many of them using the command `rubocop -a`  


## Simplecov  
[simplecov github](https://github.com/colszowka/simplecov)  
Run your tests (eg. `rspec`) and the coverage check happens automatically.  
If you then `open ./coverage/index.html` you will get a jazzy snapshot of the coverage.  

It has been added to the start of spec_helper.rb so it is available when the tests run.  
There is a section in the official readme that suggests we may need to add something to the bin rails file. I haven't done this yet:  

*to be entered below the shebang #! /usr/bin/env ruby*  

```
if ENV['RAILS_ENV'] == 'test'
  require 'simplecov'
  SimpleCov.start 'rails'
  puts "required simplecov"
end
```