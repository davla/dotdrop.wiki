# Config variables

* [Variables](#variables)
* [Profile variables](#profile-variables)
* [Variables in templates](#variables-in-templates)
* [Interpreted variables](#interpreted-variables)

---

# Variables

Variables defined in the `variables` entry of the config file can
be used in multiple parts of the config:

* dotfiles `src` and `dst` paths (see [Dynamic dotfile paths](config#dynamic-dotfile-paths))
* actions and transformations (see [Dynamic actions](config#dynamic-actions))
* external path specification (`import_variables`, `import_actions`, profiles's `import`, etc)

Config variables are recursively evaluated what means that
a config like the below
```yaml
variables:
  var1: "var1"
  var2: "{{@@ var1 @@}} var2"
  var3: "{{@@ var2 @@}} var3"
  var4: "{{@@ dvar4 @@}}"
dynvariables:
  dvar1: "echo dvar1"
  dvar2: "{{@@ dvar1 @@}} dvar2"
  dvar3: "{{@@ dvar2 @@}} dvar3"
  dvar4: "echo {{@@ var3 @@}}"
```

will result in the following available variables:
* var1: `var1`
* var2: `var1 var2`
* var3: `var1 var2 var3`
* var4: `echo var1 var2 var3`
* dvar1: `dvar1`
* dvar2: `dvar1 dvar2`
* dvar3: `dvar1 dvar2 dvar3`
* dvar4: `var1 var2 var3`

# Profile variables

Profile variables will take precedence over globally defined variables.
This means that you could do something like this:
```yaml
variables:
  git_email: home@email.com
dotfiles:
  f_gitconfig:
    dst: ~/.gitconfig
    src: gitconfig
profiles:
  work:
    dotfiles:
    - f_gitconfig
    variables:
      git_email: work@email.com
  private:
    dotfiles:
    - f_gitconfig
```

# Variables in templates

`variables` and `dynvariables` are also made available in templates
(see [Template variables](templating#template-variables)).

Variables in the config file
```yaml
variables:
  var1: some variable content
  var2: some other content
```

Can be used in any templates like this
```
var1 value is: {{@@ var1 @@}}
```

# Interpreted variables

It is also possible to have *dynamic* variables in the sense that their
content will be interpreted by the shell before being substituted.

These need to be defined in the config file under the entry `dynvariables`.

For example:
```yaml
dynvariables:
  dvar1: head -1 /proc/meminfo
  dvar2: "echo 'this is some test' | rev | tr ' ' ','"
  dvar3: /tmp/my_shell_script.sh
```

They have the same properties as [Variables](#variables).