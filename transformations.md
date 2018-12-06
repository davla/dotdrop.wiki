* [Config error with transformation list](#config-error-with-transformation-list)
* [Store encrypted dotfiles](#store-encrypted-dotfiles)
* [Read and write transformations examples](read-and-write-transformations-examples)
  * [Store compressed directories](#store-compressed-directories)
  * [Store encrypted files](#store-encrypted-files)

# Config error with transformation list

This is of interest if you get following error when running dotdrop:
```
[ERR] One transformation allowed per dotfile, error on dotfile "XXX" 
[ERR] Please modify your config file to: "trans: YYY" 
[ERR] Config format error: config is not valid
```

Transformations used to be specified as a list in the config file as shown below:
```yaml
dotfiles:
  f_secret:
    dst: ~/.secret
    src: secret
    trans:
      - gpg
```

It has been changed to allow only a single transformation per dotfile.
To fix your config file, change your entry to a single entry for your `trans` key
as shown for above example:
```yaml
dotfiles:
  f_secret:
    dst: ~/.secret
    src: secret
    trans: gpg
```

# Store encrypted dotfiles

Here's an example of part of a config file to use gpg encrypted dotfiles:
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
directory and uses gpg to decrypt it when `install` is run.

Here's how to deploy above solution:

* import the clear dotfile (what creates the correct entries in the config file)

```bash
$ dotdrop import ~/.secret
```

* encrypt the original dotfile

```bash
$ <some-gpg-command> ~/.secret
```

* overwrite the dotfile with the encrypted version

```bash
$ cp <encrypted-version-of-secret> dotfiles/secret
```

* edit the config file and add the transformation to the dotfile
  (as shown in the example above)

* commit and push the changes

# Read and write transformations examples

## Store compressed directories

This is an example on how to use transformations (read and write) to store 
compressed directories.

Config file:
```yaml
trans:
  uncompress: mkdir -p {1} && tar -xf {0} -C {1}
trans_write:
  compress: tar -cf {1} -C {0} .
config:
  backup: true
  create: true
  dotpath: dotfiles
dotfiles:
  d_somedir:
    dst: ~/.somedir
    src: somedir
    trans: uncompress                                                                                                                
    trans_write: compress
profiles:
  p1:
    dotfiles:
    - d_somedir
```

The *read* transformation `compress` is used to execute the command `mkdir -p {1} && tar -xf {0} -C {1}` before deploying the dotfile (and thus un-taring the file) and the *write* transformation `uncompress` is run when updating the dotfile to compress the directory with `tar -cf {1} -C {0} .`.

## Store encrypted files

Here's an example on using *read* and *write* transformations to store encrypted files:
```yaml
f_my_secret_file:
  dst: ~/.my_secret_file
  src: my_secret_file.gpg
  trans: gpg
  trans_write: gpg
trans:
  gpg: gpg2 -d {0} > {1}
trans_write:
  gpg: gpg2 -e {0} -o {1}
```
