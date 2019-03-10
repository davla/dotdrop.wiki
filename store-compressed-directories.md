# Store compressed directories

This is an example on how to use transformations (read and write) to store 
compressed directories.

Config file:
```yaml
trans:
  uncompress: "mkdir -p {1} && tar -xf {0} -C {1}"
trans_write:
  compress: "tar -cf {1} -C {0} ."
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

The *read* transformation `compress` is used to execute below command before deploying the dotfile (and thus un-taring the file)
```
mkdir -p {1} && tar -xf {0} -C {1}
``` 

And the *write* transformation `uncompress` is run when updating the dotfile to compress the directory with
```
tar -cf {1} -C {0} .
```