The steps for building on Mac OS X are fairly simple, and though I haven't yet been able to get `BuddyBox-PPM` to work with my Spektrum DX6, I have been able to get my mac to make some suitably freaky noises, so I'm half way there!

1. [Install Homebrew](http://brew.sh/#install)
2. Install portaudio (the audio library BuddyBox-PPM uses):

    ```
    $> brew install portaudio
    ```

3. Change BuddyBox-PPM's `Makefile` to point to your copy of portaudio; edit it and swap the line

    ```
    LINK_FLAGS:=/opt/local/lib/libportaudio.a
    ```

    for the line:

    ```
    LINK_FLAGS:=/usr/local/opt/portaudio/lib/libportaudio.a
    ```

    (I determined this location by replacing `/opt/local` with the output from the command `brew --prefix portaudio`)

4. Now build BuddyBox-PPM as per the installation instructions, then you can run!

    ```
    $> make clean && make
    $> ./BuddyBox-PPM
    BuddyBox:	Initializing.
    ```