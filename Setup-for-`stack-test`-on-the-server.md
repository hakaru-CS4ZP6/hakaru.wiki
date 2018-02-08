You must have hakaru installed before you run these steps!

1. In your `~/.bashrc` add the following line: 
```
export LOCAL_MAPLE="`which maple`"
```

2. Run `echo 'libname := "/path-to-hakaru/hakaru/maple",libname:' >> ~/.mapleinit` BE SURE TO CHANGE THE `path-to-hakaru` TO WHERE YOU HAVE HAKARU CLONED OR SO HELP ME!

3. Run maple `hakaru/maple/update-archive.mpl`

4. From the hakaru project root, run `stack test` and make sure the tests actually run.