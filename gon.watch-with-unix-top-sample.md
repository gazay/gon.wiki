Fun sample how you easily can display on web page your servers `top` in real time:

![top sample](https://github.com/gazay/gon/raw/master/doc/top_sample.png)

`app/controllers/home_controller.rb`
``` ruby
def top
  gon.watch.top = `top -l1`
end
```

`app/views/layouts/application.html.erb`
``` erb
<head>
  <title>GonTest326</title>
  <%= include_gon :watch => true %>
```

`app/views/home/top.html.erb`
``` erb
<pre id='top' style='font-family:monospace;'></pre>
```

`config/routes.rb`
``` ruby
get '/top' => 'home#top'
```

`app/assets/javascripts/home.js.coffee`
``` coffee
$(document).ready ->
  renewTop = (data) ->
    $('#top').text(data.replace(/\\n/g, "\n"))

  gon.watch('top', interval: 1000, renewTop)
```