```ruby
require "r_spec"

RSpec.describe do
  pending "is implemented but waiting" do
    expect("something").to eq("getting finished")
  end

  pending "is not yet implemented and waiting"
end
```