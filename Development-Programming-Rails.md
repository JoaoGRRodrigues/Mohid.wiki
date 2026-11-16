<!-- generated from docs/manual/development/programming/rails.md by scripts/wiki_sync.py; do not edit here -->

# Rails

Rails or [Ruby](Archive-Linux-Ruby) on Rails is a web-development framework in [ruby](Archive-Linux-Ruby) that uses the [model-view-controller (MVC)](http://en.wikipedia.org/wiki/Model-view-controller) pattern.

## Install

You need to have ruby and gems installed. Sqlite is also recommended.

```
> sudo yum install sqlite3 sqlite3-devel
> sudo gem install rails
```

## Your first rails app

```
> rails mywebapp
> cd mywebapp
> script/controller welcome hello
edit, then save, the mywebapp/app/views/welcome/hello.html.erb ...
> script/server
```

Open up in your browser *[http://localhost:3000/welcome/hello](http://localhost:3000/welcome/hello)*. That's it!

## See also

- [Ruby](Archive-Linux-Ruby)
- [Python](Archive-Linux-Python)
- [Perl](Archive-Linux-Perl)

## External links

- [Rails tutorial](http://wiki.rubyonrails.org/rails/pages/Tutorial)

