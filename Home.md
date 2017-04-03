# How to test multi channel audio on i.MX6, using the wandboard

1. Check out a vanilla kernel.  Last tested with 4.11-rc5.
1. Apply these 2 patches:
https://github.com/ccrome/linux-caleb-dev/files/891345/0001-ASoC-soc_utils-add-devicetree-bindings-to-dummy-driv.patch.txt
https://github.com/ccrome/linux-caleb-dev/files/891344/0002-Test-for-wandboard-audio.patch.txt
1. recompile bzImage, dtbs.  Be sure to remember to copy the dtbs and the new kernel to the right spots on the wandboard.
1. On the wandboard, connect P1.16 to P1.20.


Then run Arnaud's nice little program [atest](https://github.com/amouiche/atest.git).
