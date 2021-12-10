# Story Layout - Vertically vs. Horizontally

Ideally, each component within our storybook should be displayed in a dark theme and light theme. We have set up a [global renderer](../blob/development/core/.storybook/preview.js) to define how the dark theme and light theme should be aligned within our storybook. The alignment of the dark theme and light theme is defined by adding a suffix to the story name. If no suffix is provided, you will only see the light theme. 

## Horizontally - SBS (side-by-side)
The suffix `SBS` as in [`AvatarOverviewSBS`](../blob/development/core/src/components/Avatar/Avatar.stories.tsx) will align the dark theme and light theme component horizontally (side-by-side). 

## Vertically - VS
The suffix `VS` as in [`FooterOverviewVS`](../blob/development/core/src/components/Footer/Footer.stories.tsx) will align the dark theme and light theme component vertically.

# Light Theme and Dark Theme 

Per default, all our components in storybook will be shown in light theme only. However, when a suffix [SBS](https://github.com/SCALARA-GmbH/ui-core/wiki/Storybook#horizontally---sbs-side-by-side) or [VS](https://github.com/SCALARA-GmbH/ui-core/wiki/Storybook#vertically---vs) is added to the story name and the component is wrapped inside the following `div`, the dark theme will appear in storybook: 

`<div style={{ backgroundColor: theme.colors.background.primary, padding: 16 }}></div>`

See a working example of the code [here](../blob/development/core/src/components/DataTable/DataTable.stories.tsx) and its equivalent in [storybook](https://stage-ui.scalara.de/?path=/story/components-datatable--data-table-overview-vs).


