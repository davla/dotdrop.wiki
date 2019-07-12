# Use transformations

There are two types of transformations available:

* **read transformations**: used to transform dotfiles before they are installed ([Config](config) key *trans_read*)
  * Used for commands `install` and `compare`
  * They have two arguments:
    * **{0}** will be replaced with the dotfile to process
    * **{1}** will be replaced with a temporary file to store the result of the transformation

* **write transformations**: used to transform files before updating a dotfile ([Config](config) key *trans_write*)
  * Used for command `update`
  * They have two arguments:
    * **{0}** will be replaced with the file path to update the dotfile with
    * **{1}** will be replaced with a temporary file to store the result of the transformation

A typical use-case for transformations is when dotfiles need to be
stored encrypted.

Here's an example of part of a config file to use PGP encrypted dotfiles:
```yaml
dotfiles:
  f_secret:
    dst: ~/.secret
    src: secret
    trans_read: gpg
trans_read:
  gpg: gpg2 -q --for-your-eyes-only --no-tty -d {0} > {1}
```

The above config allows to store the dotfile `~/.secret` encrypted in the *dotpath*
directory and uses `gpg2` to decrypt it when `install` is run.

Note that transformations cannot be used if the dotfiles is to be linked (when `link: link` or `link: link_children`).

## Arguments and templating

Transformations also support additional positional arguments that must start from 2 (since `{0}` and `{1}` are added automatically). The transformations itself as well as its arguments can also be templated.

For example
```yaml
trans_read:
  targ: echo "$(basename {0}); {{@@ _dotfile_key @@}}; {2}; {3}" > {1}
  f_abc:
    dst: /tmp/abc
    src: abc
    trans_read: targ "{{@@ profile @@}}" lastarg
profiles:
  p1:
    dotfiles:
    - f_abc
```

will result in `abc; f_abc; p1; lastarg`
