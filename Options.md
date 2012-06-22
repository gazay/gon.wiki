### :camel_case => true

To camelize your variables in js you can use:

``` erb
<head>
  <title>some title</title>
  <%= include_gon(:camel_case => true) %>
  <!-- include your action js code with camelized variables -->
  ...
```

In your js file you will get variables with camelize after that:

``` js
alert(gon.yourInt)
alert(gon.yourOtherInt)
alert(gon.yourArray)
alert(gon.yourHash)
```

***

### :namespace => 'newNamespace'

You can change the namespace of the variables:

``` erb
<head>
  <title>some title</title>
  <%= include_gon(:namespace => 'serverExports') %>
  <!-- include your action js code with 'serverExports' namespace -->
  ...
```

In js you'll get you variables in custom namespace:

``` js
alert(customNamespace.your_int)
alert(customNamespace.your_other_int)
alert(customNamespace.your_array)
alert(customNamespace.your_hash)
```

***

### :init => true

You can initialize window.gon = {}; on each request

``` erb
<head>
  <title>some title</title>
  <%= include_gon(:init => true) %>
  <!-- include your action js code with 'serverExports' namespace -->
  ...
```

In js you don't have to check presentness of gon object:

``` js
window.gon // => {} if there was no data for current request
```

***

### :need_type => true

You can initialize script tag with type="text/javascript"

``` erb
<head>
  <title>some title</title>
  <%= include_gon(:need_type => true) %>
  <!-- include your action js code with 'serverExports' namespace -->
  ...
```

As result of `include_gon` method you'll get:

``` html
<script type='text/javascript'>window.gon=...</script>
```

***

### :need_tag => false

You can get json without script tag (kudos to @afa):

``` erb
<head>
  <title>some title</title>
  <script><%= include_gon(:need_tag => false) %></script>
  <!-- include your action js code with 'serverExports' namespace -->
  ...
```

As result of `include_gon` method you'll get:

``` html
window.gon=...
```