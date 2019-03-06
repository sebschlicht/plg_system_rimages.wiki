You want to provide single or all resized versions of an image or multiple images, e.g. to show a cropped version on some devices.

Let's assume you have an image at `images/girl-in-crowd.jpg` which shows a girl in a crowd of people.
Though you'd like to show the crowd and communicate emotions, your focus resides on the girl which is wearing one of your products.
Thus, the image should zoom in on smaller devices to still show the girl in sufficient size.

Consider you have configured an appropriate *breakpoint package* with a single breakpoint at 767px.
If you place a file `girl-in-crowd_767.jpg` in the `/images` folder, the responsive image plugin will automatically process this version instead of the original image.

In general:

    filename.jpg -> filename_max-breakpoint-width.jpg
