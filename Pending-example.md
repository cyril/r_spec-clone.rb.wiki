`pending` writes a line and runs nothing: its block, if any, is never evaluated, so it can hold what is not written yet.

```ruby
require "r_spec"

RSpec.describe "a pending example" do
  pending "is implemented but waiting" do
    expect("something").to eq("getting finished")
  end

  pending "is not yet implemented and waiting"
end
```

```console
$ ruby spec/pending_spec.rb
spec/pending_spec.rb:4: Pending: is implemented but waiting
spec/pending_spec.rb:8: Pending: is not yet implemented and waiting
```
