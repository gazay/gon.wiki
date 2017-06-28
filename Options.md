### :watch => false

[How-to watch and renew variables](https://github.com/gazay/gon/wiki/Usage-gon-watch)

***

### :camel_case => false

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

### :camel_depth => :recursive or :camel_depth => my_int

To control depth of the camelizing:

``` erb
<head>
  <title>some title</title>
  <%= include_gon(:camel_case => true, :camel_depth => 2) %>
  ...
```

Result:

``` js
alert(gon.testHash.testDepthOne.test_depth_two);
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
alert(serverExports.your_int)
alert(serverExports.your_other_int)
alert(serverExports.your_array)
alert(serverExports.your_hash)
```

***

### :init => true

To initialize window.gon = {}; on each request:

``` erb
<head>
  <title>some title</title>
  <%= include_gon(:init => true) %>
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
<script type="text/javascript">window.gon=...</script>
```

***

### :need_tag => true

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

***

### :nonce => "foo"

To allow use with strict Content Security Policy (CSP) policies, a nonce can be provided. For example, to use with the [`secure_headers` gem](https://github.com/twitter/secureheaders) (which also adds the correct CSP HTTP header to the response):

``` erb
<head>
  <title>some title</title>
  <%= include_gon(:nonce => content_security_policy_script_nonce) %>
  ...
```

Result:

``` html
<script nonce="jV3upIrd0elFqLdQfULAD4WZpNflCR8hSbb1wpah14o=">window.gon=...</script>
```
