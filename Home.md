# Welcome to the rootme-documentation wiki!

So, what is rootme? Rootme is a **Command line tool** that allows a app run by Xcode to gain **root** `uid 0 + gid 0`, and **unsandbox** status via the `struct ucred->cr_label` being nulled by `kernel write`.

### Installation
Add my Cydia [repo](https://repo.brandonplank.org) and the package should be called `rootme`, just install it, and it should add the main binary to `/usr/bin/rootme` with proper entitlements.

### How does it work?
First, we need to run `rootme` in the terminal/ssh, this should act more like a daemon waiting for calls from the app.

Now, after this, we need to setup some code in our app along with some dependencies.




