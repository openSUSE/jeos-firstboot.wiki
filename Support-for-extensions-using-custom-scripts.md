Introduction
------------

This is about extending jeos-firstboot using external files, which could add additional wizard and configuration steps.

Not only would it allow for increased modularity (e.g. splitting out WiFi support into a separate package, which would require the needed tools), it would also make it possible for third-parties to adjust it to their custom setups.

It's necessary to define a mostly stable API for such external scripts, so this document should serve as a base for collecting requirements and designing a draft.

Requirements
------------

- Adding custom wizard steps which fit to the built-in ones
- Steps can run before/after systemd-firstboot
- Dry-run functionality is still respected
- ...?