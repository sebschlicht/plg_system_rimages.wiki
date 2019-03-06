For all the web developers and curious minds out there, here is how the responsive images plugin works:

1. load configured *breakpoint packages*

1. after the webpage has been rendered by Joomla! (`onAfterRender` plugin hook): fetch all images via regular expressions

1. for each *breakpoint package*: process (unprocessed) images which match the configured CSS selector accordingly:
   1. create a compressed version, if compression enabled
   1. create one or multiple resized, compressed versions, if resizing enabled
   1. replace images in the HTML code to display the processed version(s)

## Problems

So far, we did not run into issues with this plugin.
In case you will, turn it off and clear your caches.
Though the plugin modifies the HTML code of your page it will never modify any content such as Joomla! articles directly.