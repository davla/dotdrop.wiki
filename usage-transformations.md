## Use transformations

There are two types of transformations available:

* **read transformations**: used to transform dotfiles before they are installed ([Config](#config) key *trans*)
  * Used for commands `install` and `compare`
  * They have two arguments:
    * **{0}** will be replaced with the dotfile to process
    * **{1}** will be replaced with a temporary file to store the result of the transformation

* **write transformations**: used to transform files before updating a dotfile ([Config](#config) key *trans_write*)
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
    trans: gpg
trans:
  gpg: gpg2 -q --for-your-eyes-only --no-tty -d {0} > {1}
```

The above config allows to store the dotfile `~/.secret` encrypted in the *dotpath*
directory and uses `gpg2` to decrypt it when `install` is run.

See the wiki page for a walkthrough on how to deploy this solution as well
as more information on transformations:
[wiki transformation page](https://github.com/deadc0de6/dotdrop/wiki/transformations).

Note that transformations cannot be used if the dotfiles is to be linked (when `link: true`).