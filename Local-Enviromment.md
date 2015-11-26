# Local Environment
It can be very handy to get a local copy of Jekyll running so that you can preview posts in realtime. 

## Dependencies
Install the following packages with your package manager.

* ruby
* ruby-dev
* gem

## Install

```
sudo gem install jekyll
```

To check that it's working, run `jekyll -v`. You should see a version number.

## Usage

To start the jekyll watcher, change into a Jekyll directory (it will have a `_config.yml` file). Then run:

```bash
jekyll serve
```

Jekyll will probably start on port 4000. Every time you make a change, it will rebuild the site and you can refresh the browser to see the difference.
