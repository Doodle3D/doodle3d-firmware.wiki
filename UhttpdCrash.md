# Analyzing uhttpd crashes

__TODO__: describe when this happens (sometimes in portal mode and always when webroot does not exist?).

- First, enable debug support in the binary by modifying package/network/services/uhttpd/Makefile: add `TARGET_CFLAGS += -ggdb3 -O0` below `TARGET_LDFLAGS`.
- Next, enable building the toolchain (we need a gdb which understands mips images).
- Make sure symbol stripping is disabled (under Global build settings) and check that other settings are correct as well (e.g. core dumps and process debugging enabled).
- After updating with the new firmware, enable core dumps by running `ulimit -c unlimited`.
- Stop uhttpd (`/etc/init.d/uhttpd stop`).
- Run it yourself: `uhttpd -f -p 80 -h /www`.
- Do something to make it crash and voila.
- After copying the file over to the host computer, open it in gdb with this command: `<gdb-executable> uhttpd <core-file>`.
  There must be a more logical place, but at least the gdb executable can be found under the `staging_dir/toolchain/<target-spec>/bin` directory.
  (More likely is `build_dir/target-<spec>/OpenWrt-Toolchain-<spec>/toolchain-<spec>/bin`...add it to the PATH for easier access)

## Some handy gdb commands
From [here](http://stackoverflow.com/questions/5115613/core-dump-file-analysis).

- bt			(backtrace)
- frame n		(select stack frame n)
- info locals	(display variables)
- list			(display code)
- print v

Note that remote debugging is also supported: http://wiki.openwrt.org/doc/devel/gdb.

## Further notes

- The connected issue: <<issue 3>>
- [posts about uhttpd on openwrt](https://dev.openwrt.org/search?q=uhttpd)
