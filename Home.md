# Welcome to the dotdrop wiki!

The idea of dotdrop is to have the ability to store each dotfile only once and deploy them with a different content on different hosts/setups. To achieve this, it uses [jinja2](http://jinja.pocoo.org/) which is a templating engine that allows to specify, during the dotfile installation with dotdrop, based on a selected profile, how (with what content) each dotfile will be installed.

Most information on using dotdrop are described in the [readme](https://github.com/deadc0de6/dotdrop/blob/master/README.md) but for more check:

* [a quick overview of dotdrop features](https://deadc0de.re/dotdrop/)
* [the blogpost on dotdrop](https://deadc0de.re/articles/dotfiles.html)
* [an example](https://github.com/deadc0de6/dotdrop/blob/master/README.md#example)
* [how people are using dotdrop](https://github.com/deadc0de6/dotdrop/blob/master/README.md#people-using-dotdrop)

For more examples of config file, [search github](https://github.com/search?q=filename%3Aconfig.yaml+dotdrop&type=Code).

# Wiki pages

* Documentation
  * [Installation](installation)
  * [Usage](usage)
    * [Use actions](usage-actions)
    * [Use transformations](usage-transformations)
  * [Config file format](config)
  * [Templating](templating)
* How To
  * [Store sensitive dotfiles](sensitive-dotfiles)
  * [Symlink dotfiles](symlinked-dotfiles)
  * [Handle special chars](special-chars)
  * [Manage system/global config files](global-config-files)
  * [transformations](transformations)
* [user tricks](user-tricks)
* [related projects](related-projects)
* [dependencies](dependencies)
