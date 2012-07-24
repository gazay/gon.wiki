### :watch => true

[How-to watch and renew variables](https://github.com/gazay/gon/wiki/Usage-gon-watch)

***

### :camel_case => true

To camelize variables:

``` erb
<head>
  <title>some title</title>
  <%= include_gon(:camel_case => true) %>
  <!-- include your action js code with camelized variables -->
  ...
```

Result:

``` js
alert(gon.yourInt)
alert(gon.yourOtherInt)
alert(gon.yourArray)
alert(gon.yourHash)
```

***

### :namespace => 'newNamespace'

To change the namespace of variables:

``` erb
<head>
  <title>some title</title>
  <%= include_gon(:namespace => 'serverExports') %>
  <!-- include your action js code with 'serverExports' namespace -->
  ...
```

Result:

``` js
alert(customNamespace.your_int)
alert(customNamespace.your_other_int)
alert(customNamespace.your_array)
alert(customNamespace.your_hash)
```

***

### :init => true

To initialize window.gon = {}; on each request:

``` erb
<head>
  <title>some title</title>
  <%= include_gon(:init => true) %>
  <!-- include your action js code with 'serverExports' namespace -->
  ...
```

Result: (presentness of gon object no longer must be checked)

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

Result:

``` html
<script type='text/javascript'>window.gon=...</script>
```

***

### :need_tag => false

To pull json without script tag (kudos to @afa):

``` erb
<head>
  <title>some title</title>
  <script><%= include_gon(:need_tag => false) %></script>
  <!-- include your action js code with 'serverExports' namespace -->
  ...
```

Result:

``` html
window.gon=...
```