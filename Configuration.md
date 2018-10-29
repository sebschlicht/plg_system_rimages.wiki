The plugin configuration is split up into three parts:

1. basic configuration options, shown in the plugin tab
2. breakpoint packages that apply to all images, shown in the global tab
3. breakpoint packages that apply to content (e.g. articles), shown in the content tab

## Options

Option | Description
------ | -----------
`Folder` | Folder to store and lookup responsive image versions.
`Replace Original Image` | Flag to replace original images with compressed versions on-page when processing them.
`Generate Images` | Flag to generate missing compressed and resized versions of processed images.
`Download Images` | Flag to download and process images when they're originally hosted on a remote server.

## Breakpoint Packages

Breakpoint packages consist of any number of breakpoints and feature a CSS selector that controls which images its breakpoints apply to.

Once you have defined a breakpoint packages, compressed versions of matching images will be used.
Having no breakpoint packages configured effectively disables the plugin.

### CSS Selector

The plugin uses a slimmed down version of the CSS selector, it has a greatly reduced range of functions!
The following features are supported at the moment:

* tag (e.g. `img`)
* id (e.g. `#slider img`)
* class (e.g. `img.rim`)

### Package Types and Ordering

A package can be either global or for content (e.g. articles) only.

Keep in mind that a particular image won't be processed twice.
Generally, packages are processed in the order that they're presented in the configuration.
However, content packages are processed before global packages.

## Breakpoints

Breakpoints steer the resizing feature and mainly specify widths of alternative image versions.
Each breakpoint corresponds to a resized image version that is displayed on devices with a certain viewport width.
Having no breakpoints configured effectively disables the resizing feature for the particular package.

A breakpoint consists of two widths:

The viewport width specifies the maximum width of a viewport that may use this resized version of an image.
You may choose to select this width from a list of pre-defined values, such as *Bootstrap* device widths, or enter a custom value in pixels.

The image width specifies the maximum width of the resized version of an image.
This is required to generate the resized version automatically.
If the original image doesn't exceed this width, it's not resized at all and hence won't waste disk storage or bandwidth.