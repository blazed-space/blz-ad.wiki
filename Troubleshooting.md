* Issue: _I get an error after modifying the structure of my project, what shall I do?_
> Solution: Try re-running autogen.sh first. If this doesn't help you most likely have a misconfiguration.

---

* Issue: _Once I do `make install`, `my_program` is not in the path or I cannot link against `libmy_lib.so/a`_.
> Solution: This skeleton installs by default binaries in `/usr/local/bin`, and libraries in `/usr/local/lib`. Make sure they are on the path and `LD_LIBRARY_PATH`.