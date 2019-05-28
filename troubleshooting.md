# Troubleshooting

* [Debugging](#debugging)
* [Config error with transformation list](#config-error-with-transformation-list)

---

# Debugging

Dotdrop can be more verbose by using the `-V --verbose` switch.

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
