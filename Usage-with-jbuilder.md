Use gon with [Jbuilder](https://github.com/rails/jbuilder) as with [Rabl](https://guthub.com/nesquena/rabl):

  0. Add jbuilder to your Gemfile (because of it depends on
     ActiveSuppurt '~> 3.0.0')

    `Gemfile`

    ``` ruby
    gem 'jbuilder'
    ```

  1. Create Jbuilder template.

    `app/views/posts/index.json.jbuilder`

    ``` jbuilder
    json.posts @posts, :id, :title, :body
    ```

  2. In your controller you should just call 'gon.jbuilder' - if your template in
     default directory for action. In the other case - you still can use :template option.

    ``` ruby
    def index
      # some controller logic
      @posts = Post.all

      gon.jbuilder
      # some controller logic
    end
    ```

In javascript file for view of this action write call to your variable:

Now you can use partials in jbuilder:

`app/views/posts/index.json.jbuilder`

``` jbuilder
json.partial! 'app/views/posts/_part.json.jbuilder', :comments => @posts[0].comments
```

`app/views/posts/_part.json.jbuilder`

``` jbuilder
json.comments comments.map{ |it| 'comment#' + it.id }
```

``` js
alert(gon.posts)
alert(gon.posts[0])
alert(gon.posts[0].post.body)
alert(gon.comments)
alert(gon.comments[0])
```

P.s. If you didn't put include_gon tag in your html head area - it
wouldn't work. You can read about this in common usage above.