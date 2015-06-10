Use gon to send data to js globally. 

It's as simple as writing `gon.global` instead of `gon` and the variable will not clear itself after each request. All else remains the same.

`config/initializers/some_initializer.rb (or any file that can reach Gon constant`)

```ruby
gon.global.variable = 'Some data'
```

`in some js which can reach window.gon variable`

```javascript
alert(gon.global.variable)
```