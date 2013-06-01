Release date: June 1, 2013

Link to the package: https://github.com/cms-dev/cms/archive/v0.9.1.tar.gz

Bug-fix release.


Bug-fix
-------

This CMS release updates the RPC protocol used between CMS services,
fixing a bug in message termination that could lead to loosing
messages of a specific length. In practice this specific length was
greater than any message actually used in CMS, so the bug was never
actually observed. Yet, this update eliminates the source of risk.
