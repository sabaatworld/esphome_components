# esphome_components
My collection of components for esphome

To use these components, use the [external components](https://esphome.io/components/external_components.html).

Example:
```yaml
external_components:
  - source:
      type: git
      url: https://github.com/ssieb/esphome_components
    components: [ component1, component2 ]
```

## NOTE: Some components have been merged to esphome :tada:
- keypad, matrix_keypad -> [matrix_keypad](https://esphome.io/components/matrix_keypad)
- vbus -> [Resol VBus](https://esphome.io/components/vbus)
- wiegand -> [Wiegand Reader](https://esphome.io/components/wiegand)
- kuntze -> [Kuntze pool sensor](https://esphome.io/components/sensor/kuntze)
- growatt -> [Growatt Solar](https://esphome.io/components/sensor/growatt_solar)

## Fork Maintenance (Syncing with Upstream)

This fork (`sabaatworld/esphome_components`) is pinned by commit SHA in ESPHome (loading only `components: [ desky ]`) so upstream commits are never pulled unreviewed.

To pull in upstream updates safely:

```bash
# 1. Clone (or enter your existing clone) and ensure the upstream remote exists
git clone git@github.com:sabaatworld/esphome_components.git
cd esphome_components
git remote add upstream https://github.com/ssieb/esphome_components.git 2>/dev/null || true

# 2. Fetch and inspect incoming changes (especially under components/desky/) BEFORE merging
git fetch upstream
git log --oneline master..upstream/master
git diff master..upstream/master -- components/desky/

# 3. Merge upstream into master and push
git checkout master
git merge upstream/master
git push origin master
git rev-parse HEAD
```

Then update `ref:` under `external_components` in your ESPHome device YAML (`office-desk.yaml`) to the new commit SHA, validate, compile, and OTA-install.
