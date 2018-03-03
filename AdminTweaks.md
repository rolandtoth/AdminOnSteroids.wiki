*Apply default admin theme tweaks*

A few usability mods targetting the default admin theme.

- **Make header sticky**: stick the header to the top of the browser window so it stays in place when scrolling down

- **Set wider main content**: sets the max-width of the main content from 1200px to 1600px

- **Align top menu to the left**: aligns the top menu to the left, next to the logo. This way it's easier to reach, especially on wide screens (idea by Robin S)

- **Add limit to asmSelect**: adds an integer input field "Max limit of items" to the "Input" tab of a field settings page. Here you can set a number that cannot be exceed when adding asmSelect items. This restriction is JavaScript only.

- **Add placeholder to asmSelect**: adds a text input field "Placeholder" to the "Input" tab of a field settings page. Here you can set the text that appears as a placeholder text on asmSelect fields.

- **Add search box to asmSelect**: improves asmSelect fields' usability by adding converting them to a searchable input control using [Select2.js](https://select2.org/) library. If you need to disable this feature programmatically for a field add `data-no-asm-searchbox` attribute to the field in question (eg. in modules or hooks).

- **Keep search term after select**: if asmSelect search box tweak is enabled this setting controls whether the typed search term should be kept after pressing Enter. If checked you can continue search where you were left off, which can be handy eg. if you prefix your field names.