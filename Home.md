# Dual-Kawase in GMS 2
Dual-Kawase is an [efficient](https://software.intel.com/content/www/us/en/develop/blogs/an-investigation-of-fast-real-time-gpu-based-image-blur-algorithms.html) blur algorithm first described by [Marius Bjorge](https://community.arm.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-20-66/siggraph2015_2D00_mmg_2D00_marius_2D00_slides.pdf).
It excels at high-radius blurs because it iterates across multiple resolutions, however, that also limits it to a power of 2 (2, 4, 8, 16...) radii.
If there's enough interest, perhaps I'll revisit this issue.

The blur is perfect for background blurring, bloom, soft shadows, and many other effects.
## [Direct Download](https://github.com/XorDev/Dual-Kawase/archive/main.zip)

![Blur Demo](https://i.ibb.co/KLzrJ5v/Blur4.gif)

Inspired by [Juju's Kawase](https://github.com/JujuAdams/Kawase) implementation, but with some differences (texture clamping, different downscaler, uses two surfaces).


You're free to use this how you like! Maybe [tweet](https://twitter.com/XorDev) me if you use it in-game.