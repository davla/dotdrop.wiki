# Config

The config file used by dotdrop is
[config.yaml](https://github.com/deadc0de6/dotdrop/blob/master/config.yaml).

* [Location](#location)
* [Format](#format)
  * [Actions](#actions)
  * [Transformations](#transformations)
  * [Variables](#variables)
  * [Interpreted variables](#interpreted-variables)
* Config details on
  * [Symlinking dotfiles](#symlinking-dotfiles)
  * [All dotfiles for a profile](#all-dotfiles-for-a-profile)
  * [Include dotfiles from another profile](#include-dotfiles-from-another-profile)
  * [Import profile dotfiles from file](#import-profile-dotfiles-from-file)
  * [Import variables from file](#import-variables-from-file)
  * [Import actions from file](#import-actions-from-file)
  * [Import config files](#import-config-files)
* Dynamic elements
  * [Dynamic dotfile paths](#dynamic-dotfile-paths)
  * [Dynamic actions](#dynamic-actions)

---

# Location

Unless specified dotdrop will look in following places for the config file (`config.yaml`)
and use the first one found

* current/working directory or the directory where [dotdrop.sh](https://github.com/deadc0de6/dotdrop/blob/master/dotdrop.sh) is located if used
* `${XDG_CONFIG_HOME}/dotdrop/`
* `~/.config/dotdrop/`
* `/etc/xdg/dotdrop/`
* `/etc/dotdrop/`

You can force dotdrop to use a different file either by using the `-c --cfg` cli switch
or by defining the `DOTDROP_CONFIG` environment variable.

# Format

Dotdrop config file uses [yaml](https://yaml.org/) syntax.

Content Format:

* **config** entry (mandatory): contains settings for the deployment
  * `backup`: create a backup of the dotfile in case it differs from the
    one that will be installed by dotdrop (default *true*)
  * `banner`: display the banner (default *true*)
  * `cmpignore`: list of pattern to ignore when comparing, apply to all dotfiles
    (enclose in quotes when using wildcards)
  * `create`: create directory hierarchy when installing dotfiles if
    it doesn't exist (default *true*)
  * `default_actions`: list of action's keys to execute for all installed dotfile
    (see [Use actions](usage-actions)).
  * `dotpath`: path to the directory containing the dotfiles to be managed (default `dotfiles`)
    by dotdrop (absolute path or relative to the config file location)
  * `ignoreempty`: do not deploy template if empty (default *false*)
  * `import_actions`: list of paths to load actions from
    (absolute path or relative to the config file location,
    see [Import actions from file](#import-actions-from-file))
  * EXPERIMENTAL `import_configs`: list of config file paths to be imported in
    the current config (absolute path or relative to the current config file location,
    see [Import config files](#import-config-files))
  * `import_variables`: list of paths to load variables from
    (absolute path or relative to the config file location,
    see [Import variables from file](#import-variables-from-file))
  * `keepdot`: preserve leading dot when importing hidden file in the `dotpath` (default *false*)
  * `link_dotfile_default`: set dotfile's `link` attribute to this value when undefined.
    Possible values: *nolink*, *link*, *link_children* (default: *nolink*,
    see [Symlinking dotfiles](#symlinking-dotfiles))
  * `link_on_import`: set dotfile's `link` attribute to this value when importing.
    Possible values: *nolink*, *link*, *link_children* (default: *nolink*,
    see [Symlinking dotfiles](#symlinking-dotfiles))
  * `longkey`: use long keys for dotfiles when importing (default *false*,
    see [Import dotfiles](usage#import-dotfiles))
  * `showdiff`: on install show a diff before asking to overwrite (see `--showdiff`) (default *false*)
  * `upignore`: list of patterns to ignore when updating, apply to all dotfiles
    (enclose in quotes when using wildcards, see [update dotfiles](usage#update-dotfiles))
  * `workdir`: path to the directory where templates are installed before being symlinked
    when using `link:link` or `link:link_children`
    (absolute path or relative to the config file location, defaults to *~/.config/dotdrop*)
  * DEPRECATED `link_by_default`: when importing a dotfile set `link` to that value per default (default *false*)

* **dotfiles** entry (mandatory): a list of dotfiles
  * `dst`: where this dotfile needs to be deployed (can use `variables` and `dynvariables`, make sure to quote)
  * `src`: dotfile path within the `dotpath` (can use `variables` and `dynvariables`, make sure to quote)
  * `link`: define how this dotfile is installed.
    Possible values: *nolink*, *link*, *link_children* (default: `link_dotfile_default`,
    see [Symlinking dotfiles](#symlinking-dotfiles))
  * `actions`: list of action keys that need to be defined in the **actions** entry below
    (see [Use actions](usage-actions)
  * `cmpignore`: list of patterns to ignore when comparing (enclose in quotes when using wildcards)
  * `ignoreempty`: if true empty template will not be deployed (defaults to the value of `ignoreempty` above)
  * `trans`: transformation key to apply when installing this dotfile
    (must be defined in the **trans** entry below, see [Use transformations](usage-transformations))
  * `trans_write`: transformation key to apply when updating this dotfile 
    (must be defined in the **trans_write** entry below, see [Use transformations](usage-transformations))
  * `upignore`: list of patterns to ignore when updating (enclose in quotes when using wildcards,
    see [update dotfiles](usage#update-dotfiles))
  * DEPRECATED `link_children`: if true dotdrop will create a symlink for each file under `src` (default *false*)

```yaml
  <dotfile-key-name>:
    dst: <where-this-file-is-deployed>
    src: <filename-within-the-dotpath>
    # Optional
    link: (nolink|link|link_children)
    ignoreempty: (true|false)
    cmpignore:
      - "<ignore-pattern>"
    upignore:
      - "<ignore-pattern>"
    actions:
      - <action-key>
    trans: <transformation-key>
    trans_write: <transformation-key>
```

* **profiles** entry (mandatory): a list of profiles with the different dotfiles that
  need to be managed
  * `dotfiles`: the dotfiles associated to this profile
  * `import`: list of paths containing dotfiles keys for this profile
    (absolute path or relative to the config file location,
    see [Import profile dotfiles from file](#import-profile-dotfiles-from-file)).
  * `include`: include all dotfiles from another profile 
    (see [Include dotfiles from another profile](#include-dotfiles-from-another-profile))
  * `variables`: profile specific variables 
    (see [Variables](config-variables))
  * `dynvariables`: profile specific interpreted variables
    (see [Interpreted variables](config-variables))

```yaml
  <some-profile-name-usually-the-hostname>:
    dotfiles:
    - <some-dotfile-key-name-defined-above>
    - <some-other-dotfile-key-name>
    - ...
    # Optional
    include:
    - <some-other-profile>
    - ...
    variables:
      <name>: <value>
    dynvariables:
      <name>: <value>
    import:
    - <some-path>
    - ...
```

* **actions** entry (optional): a list of action (see [Use actions](usage-actions))

```yaml
actions:
  <action-key>: <command-to-execute>
```

* **trans** entry (optional): a list of transformations (see [Use transformations](usage-transformations))

```yaml
trans:
   <trans-key>: <command-to-execute>
```

* **trans_write** entry (optional): a list of write transformations (see [Use transformations](usage-transformations))

```yaml
trans_write:
   <trans-key>: <command-to-execute>
```

* **variables** entry (optional): a list of variables (see [Variables](config-variables))

```yaml
variables:
  <variable-name>: <variable-content>
```

* **dynvariables** entry (optional): a list of interpreted variables
  (see [Interpreted variables](config-variables))

```yaml
dynvariables:
  <variable-name>: <shell-oneliner>
```

# Actions

see [Actions](usage-actions)

# Transformations

see [Transformations](usage-transformations)

# Variables

see [Variables](config-variables)

# Interpreted variables

see [Interpreted variables](config-variables)

# Symlinking dotfiles

Dotdrop is able to install dotfiles in three different ways
which are controlled by the `link` attribute of each dotfile:

* `link: nolink`: the dotfile (file or directory) is copied to its destination
* `link: link`: the dotfile (file or directory) is symlinked to its destination
* `link: link_children`: the files/directories found under the dotfile (directory) are symlinked to their destination

For more see [this how-to](symlinked-dotfiles)

# All dotfiles for a profile

To use all defined dotfiles for a profile, simply use
the keyword `ALL`.

For example:
```yaml
dotfiles:
  f_xinitrc:
    dst: ~/.xinitrc
    src: xinitrc
  f_vimrc:
    dst: ~/.vimrc
    src: vimrc
profiles:
  host1:
    dotfiles:
    - ALL
  host2:
    dotfiles:
    - f_vimrc
```

# Include dotfiles from another profile

If one profile is using the entire set of another profile, one can use
the `include` entry to avoid redundancy.

For example:
```yaml
profiles:
  host1:
    dotfiles:
      - f_xinitrc
    include:
      - host2
  host2:
    dotfiles:
      - f_vimrc
```
Here profile *host1* contains all the dotfiles defined for *host2* plus `f_xinitrc`.

For more advanced use-cases variables
([variables](config-variables) and [dynvariables](config-variables)
can be used to specify the profile to include in a profile

For example:
```yaml
variables:
  var1: "john"
dynvariables:
  d_user: "echo $USER"
profiles:
  profile_john:
    dotfiles:
    - f_john_dotfile
  profile_bill:
    dotfiles:
    - f_bill_dotfile
  p1:
    include:
    - "profile_{{@@ d_user @@}}"
  p2:
    include:
    - "profile_{{@@ var1 @@}}"
```

# Import profile dotfiles from file

Profile's dotfiles list can be loaded from external files
by specifying their paths in the config entry `import` under the specific profile.

The paths can be absolute or relative to the config file location.

`config.yaml`
```yaml
dotfiles:
  f_abc:
    dst: ~/.abc
    src: abc
  f_def:
    dst: ~/.def
    src: def
  f_xyz:
    dst: ~/.xyz
    src: xyz
profiles:
  p1:
    dotfiles:
    - f_abc
    import:
    - somedotfiles.yaml
```

`somedotfiles.yaml`
```
dotfiles:
  - f_def
  - f_xyz
```

Variables can be used in `import` and would allow to do something like
```yaml
import:
- profiles.d/{{@@ profile @@}}.yaml
```

# Import variables from file

It is possible to load variables/dynvariables from external files by providing their
paths in the config entry `import_variables`.

The paths can be absolute or relative to the config file location.

`config.yaml`
```yaml
config:
  backup: true
  create: true
  dotpath: dotfiles
  import_variables:
  - variables.d/myvars.yaml
```

`variables.d/myvars.yaml`
```yaml
variables:
  var1: "extvar1
dynvariables:
  dvar1: "echo extdvar1"
```

# Import actions from file

It is possible to load actions from external files by providing their
paths in the config entry `import_actions`.

The paths can be absolute or relative to the config file location.

`config.yaml`
```yaml
config:
  backup: true
  create: true
  dotpath: dotfiles
  import_actions:
  - actions.d/myactions.yaml
dotfiles:
  f_abc:
    dst: ~/.abc
    src: abc
    actions:
      - dateme
```

`actions.d/myactions.yaml`
```yaml
actions:
  dateme: date > /tmp/timestamp
```

External variables will take precedence over variables defined within
the source config file.

# Import config files

**WARNING** this feature is still experimental, and might have unexpected
consequences. In particular, it might add to the current `config.yaml` file
something from the included configs when importing dotfiles in dotdrop
(`dotdrop import`).

Whole config files can be imported. This means making the following available
from the imported config file in the initial config file:
- dotfiles
- profiles
- actions
- read transformations
- write transformations
- variables (both static and dynamic)
- dynamic variables

Config file paths can be absolute or relative to the importing config file
location. Actions and variables are available also when loaded in the imported
config from external files (via `import_actions` or `import_variables`), that
is to say that config files are imported recursively.

`config.yaml`
```yaml
config:
  backup: true
  create: true
  dotpath: dotfiles
  import_configs:
  - other-config.yaml
dotfiles:
  f_abc:
    dst: ~/.abc
    src: abc
    actions:
    - show
profiles:
  my-host:
    dotfiles:
    - f_abc
    - f_def
  my-haskell:
    include:
    - other-host
```

`other-config.yaml`
```yaml
config:
  backup: true
  create: true
  dotpath: dotfiles-other
  import_actions:
  - actions.yaml
dotfiles:
  f_def:
    dst: ~/.def
    src: def
  f_ghci:
    dst: ~/.ghci
    src: ghci
profiles:
  other-host:
    dotfiles:
    - f_gchi
```

`actions.yaml`
```yaml
actions:
  post:
    show: less
```

In this example `config.yaml` imports `other-config.yaml`. The dotfile `f_def`
used in the profile `my-host` is defined in `other-config.yaml`, and so is the
profile `other-host` included from `my-haskell`. The action `show` is defined
in `actions.yaml`, which is in turn imported by `other-config.yaml`.

# Dynamic dotfile paths

Dotfile source (`src`) and destination (`dst`) can be dynamically constructed using
defined variables ([variables and dynvariables](config-variables)).

For example to have a dotfile deployed on the unique firefox profile where the
profile path is dynamically found using a shell oneliner stored in a dynvariable:
```yaml
dynvariables:
  mozpath: find ~/.mozilla/firefox -name '*.default'
dotfiles:
  f_somefile:
    dst: "{{@@ mozpath @@}}/somefile"
    src: firefox/somefile
profiles:
  home:
    dotfiles:
    - f_somefile
```

Make sure to quote the path in the config file.

# Dynamic actions

Variables ([variables and dynvariables](config-variables)) can be used
in actions for more advanced use-cases:

```yaml
dotfiles:
  f_test:
    dst: ~/.test
    src: test
    actions:
      - cookie_mv_somewhere "/tmp/moved-cookie"
variables:
  cookie_dir_available: (test -d /tmp/cookiedir || mkdir -p /tmp/cookiedir)
  cookie_header: "{{@@ cookie_dir_available @@}} && echo 'header' > /tmp/cookiedir/cookie"
  cookie_mv: "{{@@ cookie_header @@}} && mv /tmp/cookiedir/cookie"
actions:
  cookie_mv_somewhere: "{{@@ cookie_mv @@}} {0}"
```

Make sure to quote the actions using variables.
