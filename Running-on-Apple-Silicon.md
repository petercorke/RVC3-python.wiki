Follow the [install process here](https://github.com/petercorke/RVC3-python/README.md), then test the install by running

```shell
rvctool
```

If you get errors related to `libomp.dylib` then the following fix worked for me:

```shell
brew install libomp
```
and you need to have [brew](https://brew.sh) installed (if you don't use it already, it is a super convenient way to install
lots of tools from Linux world).

Now the test should work

```shell
rvctool
```

Any other errors, search online for a fix.

