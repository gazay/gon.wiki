```ruby
# spec/support/shared_contexts/gon.rb
shared_context :gon do
  let(:gon) { RequestStore.store[:gon].gon }
  before do
  Gon.clear
end
end
```
```ruby
# spec/controllers/thingies_controller_spec.rb
RSpec.describe ThingiesController do
  include_context :gon

  describe 'GET #new' do
    it 'gonifies as expected' do
      get :new, {}, valid_session
      expect(gon['key']).to eq :value
    end
  end
end
```
If you'd rather not stick with certain _controller_ or _action_ for the `gon`-related specs (let's say you have a `gon`-related method in your `ApplicationController` with `before_action :gon_related_method`), you could use [Anonymous controller][1] approach:

```ruby
RSpec.describe ApplicationController do
  include_context :gon

  controller do
    def index
      render text: :whatever
    end
  end

  describe '#gon_related_method' do
    it 'gonifies as expected' do
      get :index
      expect(gon['key']).to eq :value
    end
  end
end
```

  [1]: https://www.relishapp.com/rspec/rspec-rails/docs/controller-specs/anonymous-controller