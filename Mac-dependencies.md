## User install notes
- Download the [Blender PIP](https://github.com/hannesdelbeke/blender_pip) addon (download [ZIP](https://github.com/hannesdelbeke/blender_pip/archive/refs/heads/master.zip)) (don't unzip, mac might automatically unzip)
- install the Blender PIP addon in Blender, (official [installing add-ons](https://docs.blender.org/manual/en/latest/editors/preferences/addons.html#installing-add-ons) docs)
    - Open the Blender `preferences` window
    - go to the `add-ons` tab
    - click `install` button, and browse to the ZIP (note that mac might auto unwrap the ZIP on download, in that case rezip it)
    - `Refresh` add-ons, and search in the addon tab for `Development: Python Module Manager`
- Use it to install the PyPI module `iterm2` and `PyObjC` in your Blender Python environment.
- restart Blender.

---

## Dev notes
- `PyObjC` installs `Appkit` correctly, don't install `Appkit` directly!

TODO
- double check `iterm2` is still needed
- automate dependencies on `bqt` pip install

