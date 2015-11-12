## Generally 
- Replace `striptags` with `strip_tags`
- Replace `_site_root` with `site_root`
- Regex replace `theme:partial src="([a-z]+)"` with `partial:\1`

## On Pages
- For now, use `nav` to mimic `pages:listing`

## On Fieldsets
- `include` is no longer supported. New method coming soon.

## Users
- stick with using `email` as the log-in credential 
- Try adding the `password: "******"` field if you need to reset manually


## With Addons 
- To get addon path
  - v1: `Config::getAddOnsPath($addonName)`
  - v2: `addons_path($addonName)`
- To get addon name from `meta.yaml`: `getAddonName()`
- To get addon name from class name: `getAddonClassName()`
- To fetch tag parameter
  - v1: `$this->fetchParam('param_name', null, null, false, false)`
  - v2: `$this->get('param_name');`