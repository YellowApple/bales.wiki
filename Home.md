```ruby
require 'bales'
module WikiWelcome
  class Application < Bales::Application
    action do
      puts "Welcome to the Ruby on Bales wiki!"
    end
    parse_and_run
  end
end
```