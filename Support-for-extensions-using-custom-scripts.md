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

Ideas
-----

- Folder for module scripts: `/usr/share/jeos-firstboot`
- Source all module files in alphabetical order
- Use hooks for interfacing (`modulename_hookname`):
  - `systemd_firstboot` to add arguments to systemd_firstboot (interfaced using a global variable?)
  - `post` is run after interactive parts
  - `cleanup` for cleaning up on exit
- If a module does not define a hook, nothing bad shall happen