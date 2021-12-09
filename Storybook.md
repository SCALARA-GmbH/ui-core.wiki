# Story Layout - Vertically vs. Horizontally

Ideally, each component within our storybook should be displayed in a dark theme and light theme. We have set up a [global renderer](../blob/development/core/.storybook/preview.js) to define how the dark theme and light theme should be aligned within our storybook. The alignment of the dark theme and light theme is defined by adding a suffix to the story name. If no suffix is provided, you will only see the light theme. 

## Horizontally - SBS (side-by-side)
The suffix `SBS` as in [`AvatarOverviewSBS`](../blob/development/core/src/components/Avatar/Avatar.stories.tsx) will align the dark theme and light theme component horizontally (side-by-side). 

## Vertically - VS
The suffix `VS` as in [`FooterOverviewVS`](../blob/development/core/src/components/Footer/Footer.stories.tsx) will align the dark theme and light theme component vertically.