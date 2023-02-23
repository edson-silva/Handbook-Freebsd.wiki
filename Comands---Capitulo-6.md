Chapter 6. Playing with Multimedia

IN THIS CHAPTER

Playing music with play, ogg123, and mpg321

Adjusting audio with alsamixer and aumix

Ripping music CDs with cdparanoia

Encoding music with oggenc, flac, and lame

Converting audio files with sox

Transforming digital images with convert

There's no need to go to a GUI tool, if all you need to do is play a song or convert an image or audio file to a different form. There are commands for working with multimedia files (audio or images) that are quick and efficient if you find yourself working from the shell. And if you need to manipulate batches of multimedia files, the same command you use to transform one file can be added to a script to repeat the process on many files.

This chapter focuses on tools for working with audio and digital image files from the shell.
Working with Audio

There are commands available for BSD systems that can manipulate files in dozens of audio formats. Commands such as ogg123, mpg321, and play can be used to listen to audio files. There are commands for ripping songs from music CDs and encoding them to store efficiently. There are even commands to let you stream audio so anyone on your network can listen to your playlist.
Starting with Audio

Your BSD system may not be configured to play sound when you first install it. If that's the case, you need to load the appropriate drivers for your sound card to work. The drivers for many popular sound cards are already included with FreeBSD. Here is a quick procedure to find and configure sound in FreeBSD:

# dmesg | grep -i audio       Check if your sound card was detected
pcmO: <AudioPCI ES1373-B> port 0xdf00-0xdf3f irq 6 at device 7.0 on
pci1
# lspci | grep -i audio       List PCI audio devices (from pciutils
package)
01:07.0 Multimedia audio controller: Ensoniq ES1371 [AudioPCI-97]
(rev 06)

Next check the /boot/defaults/loader.conf file to find the module for your card. Don't edit that file! Instead, add entries to /boot/loader.conf to enable sound and load your sound card's driver. In my case, I added this and rebooted:

sound_load="YES"          # Digital sound system
snd_es137x_load="YES"     # es137x

If you are not sure exactly which sound card you have, you can try loading all sound drivers with the line snd_driver_load="YES" instead of the es137x line shown above. After reboot, sound devices in /dev that should now be available include dsp, dsp0.0, audio, audio0.0, mixerO, and sndstat. (The devices you get depend on your sound card.) Type this to see if the sound module was properly configured:

$ cat /dev/sndstat      Check your installed audio device
FreeBSD Audio Driver (newpcm)
Installed devices:
pcm0: <AudioPCI ES1373-B> at io 0xdf00 irq 6 kld snd_es137x
      (1p/1r/0v channels duplex default)

Some sound commands let you enter a specific device, which is particularly useful if you have multiple sound cards or CD drives. Mixing applications use /dev/mixer0 by default. Your CD device is likely /dev/acd0. For some reason, permissions on /dev/acd0 are closed to all but root, by default. So, as root, you might need to open permissions to let regular users play music from a CD as follows:

$ chmod 666 /dev/acd0    Open permissions so any user can play CDs.

Next, check out the Adjusting Audio Levels section and then try playing some audio. For the audio players described in the rest of this section, you can install the following packages: sox, vorbis-tools, libvorbis, mpg123, and aumix. For audio ripping and encoding, you can install packages such as cdparanoia and flac. You can use pkg_add -r package to install any of those packages.
Playing Music

Depending on the audio format you want to play, several command line players are available for BSD. The play command (based on the sox facility, described later), can play audio files in multiple, freely available formats. You can use ogg123 to play popular open source music formats, including Ogg Vorbis, Free Lossless Audio Codec (FLAC) and Speex files. The mpg321 player, which is available in the FreeBSD software repository, is popular for playing MP3 music files.

Type play -h to see audio formats and effects available to use with play:

$ play -help
    ...
Supported file formats: aiff al au auto avr cdr cvs dat vms hcom la lu maud nul
ossdsp pre raw sb sf si smp sndt sph 8svx sw txw ub ul uw voc vox wav wve

Supported effects: avg band bandpass bandreject chorus compand copy dcshift
deemph earwax echo echos fade filter flanger highp highpass lowp lowpass mask
mcompand noiseprof noisered pan phaser pick pitch polyphase rate repeat resample
reverb reverse silence speed stat stretch swap synth trim vibro vol

Here are some examples of playing files using play:

$ play inconceivable.wav    Play WAV file (maybe ripped from CD)
$ play *.wav                Play all WAV files in directory (up to 32)
$ play hi.au vol .6         AU file, lower volume (can lower distortion)
$ play -r 14000 short.aiff  AIFF, sampling rate of 14000 hertz
$ play song.wav speed 2     Speed up playback (to sing like the Chipmunks)

If you don't have any audio files available, there's an audio file you can play to get a quick doink here: /usr/local/lib/firefox/res/samples/test.wav.

Here are examples for playing Ogg Vorbis (www.vorbis.com) files with ogg123:

$ ogg123 mysong.ogg                Play ogg file
$ ogg123 http://vorbis.com/music/Lumme-Badloop.ogg    Play Web address
$ ogg123 -z *.ogg                  Play files in pseudo-random order
$ ogg123 -Z *.ogg                  Same as -z, but repeat forever
$ ogg123 /var/music/               Play songs in /var/music and sub directories
$ ogg123 -@ myplaylist             Play songs from playlist

A playlist is simply a list of directories or individual Ogg files to play When a directory is listed, all Ogg files are played from that directory or any of its subdirectories. When playing multiple files, press Ctrl+C to skip to the next song. Press Ctrl+C twice to quit.

To use the mpg321 player to play MP3 files, you need to install the mpg321 package (pkg_add -r mpg321). Here are examples for playing MP3 audio files with mpg321:

$ mpg321 yoursong.mp3             Play MP3 file
$ mpg321 -@ mp3list               Play songs from playlist of MP3s
$ cat mp3list | mpg321 -@ -       Pipe playlist to mpg321
$ mpg321 -z *.mp3                 Play files in pseudo-random order
$ mpg321 -Z *.mp3                 Same as -z, but repeat forever

An mpg321 playlist is simply a list of files. You can produce the list using a simple ls command and directing the output to a file. Use full paths to the files, unless you plan to use the list from a location from which relative paths make sense.
Adjusting Audio Levels

Open Source Sound System (OSS) is the default sound system for most BSD systems. If you configured sound as described earlier in this chapter, you should be able to adjust audio levels using tools such as mixer and aumix.

The mixer utility provides a very simple way to adjust audio levels for OSS sound applications. Here are examples of the mixer for viewing and adjusting audio levels:

$ mixer             Show mixer levels
Mixer vol      is currently set to  88:88
Mixer pcm      is currently set to   0:88
Mixer speaker  is currently set to   0:0
Mixer line     is currently set to   0:0
Mixer mic      is currently set to 100:100
  ...
$ mixer -s          Output mixer levels in form when you can restore later
vol 10:80 pcm 0:76 speaker 0:0 line 0:0 mic 100:100 cd 100:100 rec 0:0 igain
100:100 ogain 99:99 line1 99:99 phin 100:100 phout 100:100 video 68:68 =rec mic
$ mixer vol −10     Increase volume 10%
$ mixer vol −20     Decrease volume 20%
$ mixer vol 80:60   Set left volume to 80% and right volume to 60%
$ mixer =rec cd     Change recording device to cd

The mixer channels you have depend on the channels available on your sound card. Besides volume (vol), you can adjust any of the levels shown above (pcm, speaker, line, and so on) in the same way.

The aumix audio mixing application (aumix packages) can operate in screen-oriented or plain command mode. In plain text you use options to change or display settings. Here are examples of aumix command lines:

$ aumix                 With no options, aumix runs screen-oriented
$ aumix -q              Show left/right volume and type for all channels
$ aumix -l q -m q       List current settings for line and mic only
$ aumix -v 80 -m 0      Set volume to 70% and microphone to 0
$ aumix -m 80 -m R -m q Set mic to 80%, set it to record, list mic

When run screen-oriented, aumix displays all available audio channels. In screen-oriented mode, use keys to highlight and change displayed audio settings. Use PageUp, PageDown, up arrow, and down arrow keys to select channels. Use right or left arrow keys to increase or decrease volume. Type m to mute the current channel. Press the spacebar to select the current channel as the recording device. If a mouse is available, you can use it to select volume levels, balance levels, or the current recording channel.
Ripping CD Music

To be able to play your personal music collection from your BSD system, you can use tools such as cdparanoia to rip tracks from music CDs to wave files on your hard disk. The ripped files can then be encoded to save disk space, using tools such as oggenc (Ogg Vorbis), flac (FLAC), or lame (MP3).
Note

There are some excellent graphical tools for ripping and encoding CDs, such as grip and sound-juicer. Because they are CDDB-enabled, those tools can also use information about the music on the CD to name the output files (artist, album, song, and so on). This section, however, describes how to use some of the underlying commands to rip and encode CD music manually.

Using cdparanoia, you can check that your CD drive is capable of ripping Compact Disc Digital Audio (CDDA) CDs, retrieve audio tracks from your CD's drive and copy them to hard disk. Start by inserting a music CD in your drive and typing the following:

$ cdparanoia -vsQ
    ...
Checking /dev/acd0 for cdrom...
Verifying CDDA command set...
    ...
Table of contents (audio tracks only):
track        length               begin        copy pre ch
===========================================================
  1.    18295 [04:03.70]        0 [00:00.00]    no   no  2
  2.    16872 [03:44.72]    18295 [04:03.70]    no   no  2
    ...
 11.    17908 [03:58.58]   174587 [38:47.62]    no   no  2
 12.    17342 [03:51.17]   192495 [42:46.45]    no   no  2
TOTAL  209837 [46:37.62]    (audio only)

The snipped output shows cdparanoia checking the capabilities of /dev/acd0, and verifying that the drive can handle CDDA information. Finally, it prints information about each track. Here are examples of cdparanoia command lines for ripping a CD to hard drive:

$ cdparanoia -B                  Rip tracks as WAV files by track name
$ cdparanoia -B -- "5-7"         Rip tracks 5-7 into separate files
$ cdparanoia -- "3-8" abc.wav    Rip tracks 3-8 to one file (abc.wav)
$ cdparanoia -- "1:[40]-"        Rip tracks 1 from 40 secs in to end
$ cdparanoia -f -- "3"           Rip track 3 and save to AIFF format
$ cdparanoia -a -- "5"           Rip track 5 and save to AIFC format
$ cdparanoia -w -- "1" my.wav    Rip track 1 and name it my.wav

Encoding Music

After a music file is ripped from CD, encoding that file to save disk space is usually the next step. Popular encoders include oggenc, flac, and lame, for encoding to Ogg Vorbis, FLAC, and MP3 formats, respectively.

With oggenc, you can start with audio files or streams in WAV, AIFF, FLAC, or raw format and convert them to Ogg Vorbis format. Although Ogg Vorbis is a lossy format, the default encoding from WAV files still produces very good quality audio and can result in a file that's about one-tenth the size. Here are some examples of oggenc:

$ oggenc ab.wav                       Encodes WAV to Ogg (ab.ogg)
$ oggenc ab.flac -o new.ogg           Encodes FLAC to Ogg (new.ogg)
$ oggenc ab.wav -q 9                  Raises encoding quality to 9

By default, the quality (-q) of the oggenc output is set to 3. You can set quality to any number from −1 to 10 (including fractions such as 5.5). You can also add information to the resulting Ogg file, as follows:

$ oggenc NewSong.wav -o NewSong.ogg \
    -a Bernstein -G Classical       \
    -d 06/15/1972 -t "Simple Song"  \
    -l "Bernsteins Mass"            \
    -c info="From Kennedy Center"   \

The command just shown converts MySong.wav to MySong.ogg. The artist name is Bernstein and the music type is Classical. The date is June 15, 1972, the song title is Simple Song and the album name is Bernsteins Mass. A comment is From Kennedy Center. The backslashes aren't needed if you just keep typing the whole command on one line. However, if you do add backslashes, make sure there are no spaces after the backslash.

The preceding example adds information to the header of the resulting Ogg file. You can see the header information, with other information about the file, using ogginfo:

$ ogginfo NewSong.ogg
Processing file "NewSong.ogg"...
      ...
Channels: 2
Rate: 44100
Nominal bitrate: 112.000000 kb/s
User comments section follows...
        info=From Kennedy Center
        title=Simple Song
        artist=Bernstein
        genre=Classical
        date=06/15/1972
        album=Bernsteins Mass
Vorbis stream 1:
        Total data length: 3039484 bytes
        Playback length: 3m:25.240s
        Average bitrate: 118.475307 kb/s
Logical stream 1 ended

Here you can see that comments were added during encoding. The -c option was used to set an arbitrary field (in this case, info) with some value to the header. Besides the comments information, you can see that this file has two channels and was recorded at a 44100 bitrate. You can also see the data length, playback time, and average bitrate.

The flac command is an encoder similar to oggenc, except that the WAV, AIFF, RAW, FLAC or Ogg file is encoded to a FLAC file. Because flac is a free lossless audio codec, it is a popular encoding method for those who want to save some space, but still want top quality audio output. Using default values, our encoding from WAV to FLAC resulted in files one-half the size, as opposed to one-tenth the size with oggenc. However, the resulting FLAC file will have no loss of quality from the original WAV file, with the OGG file will lose some quality. Here is an example of the flac command:

$ flac now.wav                      Encodes WAV to FLAC (now.flac)
$ sox now.wav now.aiff              Encodes WAV to AIFF (now.flac)
$ flac now.aiff -o now2.flac        Encodes AIFF to FLAC (now.flac)
$ flac −8 top.wav -o top.flac       Raises compression level to 8

Compression level is set to −5 by default. A range from −0 to −8 can be used, with the highest number giving the greatest compression and the lower number giving faster compression time. The flac command can also be used to add an image to the FLAC file. Here's an example:

$ flac hotsong.wav -o hotsong.flac \   Encodes WAV to FLAC (now.flac)
         --picture=cover.jpg           Adds cover.jpg to FLAC file

With an image embedded into the FLAC audio file, music players such as Rhythmbox can display the embedded image when the song is playing. So, a CD cover or image from a music video can be used in the FLAC file. (Note that the picture feature is not available for flac on all BSD systems.)

To convert files to MP3 format using the lame command, you must first install the lame package. If lame is not available on your BSD system (there are patent issues associated with MP3 encoding), try the twolame command (twolame package). Here are some examples of the lame command to encode from WAV and AIFF files:

$ lame in.wav                         Encodes WAV to MP3 (in.wav.mp3)
$ lame tune.aiff -o tune.mp3          Encodes AIFF to MP3 (tune.mp3)
$ lame -h -b 64 -m m in.wav out.mp3   High quality, 64-bit, mono mode
$ lame -q 0 in.wav -o abcHQ.mp3       Encode with quality set to 0

With lame, you can set the quality from 0 to 9 (5 is the default). Setting quality to 0 uses the best encoding algorithms, while setting it to 9 disables most algorithms (but the encoding process moves much faster). As with oggenc, you can add tag information to your MP3 file that can be used later when you play back the file. Here's an example:

$ lame NewSong.wav NewSong.mp3    \
    --ta Bernstein --tg Classical \
    --ty 1972 --tt "Simple Song"  \
    --tl "Bernsteins Mass"        \
    --tc "From Kennedy Center"

Like the wav to ogg example shown earlier in this chapter, the command just shown converts MySong.wav to MySong.mp3. As before, the artist name is Bernstein and the music type is Classical. The year is 1972, the song title is Simple Song and the album name is Bernsteins Mass. A comment is From Kennedy Center. The backslashes aren't needed if you just keep typing the whole command on one line. However, if you do add backslashes, make sure there are no spaces after the backslash.

The tag information appears on the screen in graphical MP3 players (such as Rhythmbox and Totem, when they have been enabled to play MP3 format). You can also see tag information when you use command line players, such as the following mpg321 example:

$ mpgl23 NewSong.mp3
High Performance MPEG 1.0/2.0/2.5 Audio Player for Layer 1, 2, and 3.
   ...
Title  : Simple Song                    Artist: Bernstein
Album  : Bernsteins Mass                Year  : 1972
Comment: From Kennedy Center            Genre : Classical

Playing MPEG stream from NewSong.mp3 ...
MPEG 1.0 layer III, 128 kbit/s, 44100 Hz joint-stereo

Converting Audio Files

The sox utility is an extremely versatile tool for working with audio files in different freely available formats. Here are a few examples of things you can do with sox:

The following command concatenates two WAV files to a single output file:

$ sox head.wav tail.wav output.wav

This command mixes two wave files:

$ soxmix soundl.wav sound2.wav output.wav

To use sox to display information about a file, use the stat effect as follows:

$ sox sound1.wav -e stat
Samples read:             208512
Length (seconds):       9.456327
Scaled by:          2147483647.0
Maximum amplitude:      0.200592
Minimum amplitude:     −0.224701
Midline amplitude:     −0.012054
Mean    norm:           0.030373
Mean    amplitude:      0.000054
RMS     amplitude:      0.040391
Maximum delta:          0.060852
Minimum delta:          0.000000
Mean    delta:          0.006643
RMS     delta:          0.009028
Rough   frequency:           784
Volume adjustment:         4.450

Use trim to delete seconds of sound from an audio file. For example:

$ sox sound1.wav output.wav trim 4      Trim 4 seconds from start
$ sox sound1.wav output.wav trim 2 6    Keep from 2-6 seconds of file

The first example deletes the first 4 seconds from sound1.wav and writes the results to output.wav. The second example takes sound1.wav, keeps the section between second 2 and second 6 and deletes the rest, and writes to output.wav.
Transforming Images

With directories full of digital images, the ability to manipulate images from the command line can be a huge time saver. The ImageMagick package (available with FreeBSD) comes with some very useful tools for transforming your digital images into forms you can work with. This section shows some commands for manipulating digital images, and provides examples of simple scripts for making those changes in batches.
Getting Information about Images

To get information about an image, use the identify command, as follows:

$ identify p2090142.jpg
p2090142.jpg JPEG 2048×1536+0+0 DirectClass 8-bit 402.037kb
$ identify -verbose p2090142.jpg | less
Image p2090142.jpg
  Format: JPG (Joint Photographic Experts Group JFIF format)
  Standard deviation: 61.1665 (0.239869)
  Colors: 205713
  Rendering intent: Undefined
  Resolution: 72×72
  Units: PixelsPerInch
  Filesize: 402.037kb
  Interlace: None
  Background color: white
  Border color: rgb(223,223,223)
  Matte color: grey74
  Transparent color: black
  Page geometry: 2048×1536+0+0
  Compression: JPEG
  Quality: 44

The first command in the preceding example displays basic information about the image (its file name, format, geometry, class, channel depth, and file size). The second command shows every bit of information it can extract from the image. In addition to the information you see in the example, the verbose output also shows creation times, the type of camera used, aperture value, and ISO speed rating.
Converting Images

The convert command is the Swiss Army knife of file converters. Here are some ways to manipulate images using the convert command. The following examples convert image files from one format to another:

$ convert tree.jpg tree.png        Convert a JPEG to a PNG file
$ convert icon.gif icon.bmp        Convert a GIF to a BMP file
$ convert photo.tiff photo.pcx     Convert a TIFF to a PCX file

Image types that convert supports include JPG, BMP, PCX, GIF, PNG, TIFF, XPM, and XWD. Here are examples of convert being used to resize images:

$ convert -resize 1024×768 hat.jpg hat-sm.jpg
$ convert -sample 50%×50% dog.jpg dog-half.jpg

The first example creates an image (hat-sm.jpg) that is 1024 × 768 pixels. The second example reduced the image dog.jpg in half (50%×50%) and saves it as dog-half.jpg.

You can rotate images from 0 to 360 degrees. Here are examples:

$ convert -rotate 270 sky.jpg sky-final.jpg      Rotate image 270 degrees
$ convert -rotate 90 house.jpg house-final.jpg   Rotate image 90 degrees

You can add text to an image using the -draw option:

$ convert -fill black -pointsize 60 -font helvetica   \
    -draw 'text 10,80 "Copyright NegusNet Inc."'   \
    p1O.jpg p10-cp.jpg

The previous example adds copyright information to an image, using 60-point black Helvetica font to write text on the image. The text is placed 10 points in and 80 points down from the upper left corner. The new image name is p10-cp.jpg, to indicate that the new image had copyright information added.

Here are some interesting ways to create thumbnails with the convert command:

$ convert -thumbnail 120×120 a.jpg a-a.png
$ convert -thumbnail 120×120 -frame 40×40 a.jpg a-b.png
$ convert -thumbnail 120×120 -frame 40×40 -rotate 10 \
       -background red a.jpg a-c.png

All three examples create a 120 × 120 thumbnail. The second adds the -frame option to put a border around the thumbnail, so it looks like a picture frame. The last example sets the -rotate angle to 10, so that the image looks slightly askew, and fills the background in red. [Figure 6-1](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch06.html#use_convert_to_create_a_regular_comma_fr) shows the results of these three examples.
Use convert to create a regular, framed, and angled thumbnail.

Figure 6-1. Use convert to create a regular, framed, and angled thumbnail.

Besides the things you can do to make images useful and manageable, there are also ways of making your images fun and even weird. Here are some examples:

$ convert -sepia-tone 75% house.jpg oldhouse.png
$ convert -charcoal 5 house.jpg char-house.png
$ convert -colorize 175 house.jpg color-house.png

The -sepia-tone option gives the image an "old west" sort of look. The -charcoal option makes the image look as if the picture was hand-drawn using charcoal. By using the -colorize option, every pixel in the image is modified using the colorize number provided (175 in this case). [Figure 6-2](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch06.html#start_with_a_normal_image_and_sepiatone) shows the original house picture in the upper-left corner, the sepiatone in the upper right, the charcoal in the lower left, and the colorized house in the lower right.
Start with a normal image and sepiatone, charcoal, and colorize it.

Figure 6-2. Start with a normal image and sepiatone, charcoal, and colorize it.

If you are looking for one more example of weird image conversions, try swirling your image. For example, use this command to get a picture like the one shown in [Figure 6-3](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch06.html#give_your_vacation_pictures_a_swirl.):

$ convert -swirl 300 photo.pcx weird.pcx

Give your vacation pictures a swirl.

Figure 6-3. Give your vacation pictures a swirl.
Converting Images in Batches

Most of the image conversions described in this chapter can be done quite easily using a graphical image manipulation tool such the GIMP. However, where the convert commands we described can really shine are when you use them in scripts. So instead of resizing, rotating, writing on, or colorizing a single file, you can do any (or all) of those things to a whole directory of files.

You may want to create thumbnails for your duck decoy collection images. Or perhaps you want to reduce all your wedding photos so they can play well on a digital photo frame. You might even want to add copyright information to every image in a directory before you share them on the Web. All these things can be done quite easily with the convert commands already described and some simple shell scripts.

Here's an example of a script you can run to resize an entire directory of photos to 1024 × 768 pixels to play on a digital photo frame:

$ cd $HOME/myimages
$ mkdir small
$ for pic in 'ls *.tif'
do
    echo "converting $pic"
    convert -resize 1024×768 $pic small/sm-$pic
done

Before running the script, this procedure changes to the $HOME/myimages directory (which happens to contain a set of high-resolution images). Then it creates a subdirectory to hold the reduced images called small. The script itself starts with a for loop that lists each file ending in .tif in the current directory (you might need to make that .jpg or other image suffix). Then, each file is resized to 1024 × 768 and copied to the small directory, with sm- added to each file name.

Using that same basic script, you can use any of the convert command lines shown earlier, or make up your own to suit your needs. You might be able to convert a whole directory of images in a few minutes that would have taken you hours of clicking in the GUI.
Summary

The shell can provide a quick and efficient venue for working with your audio and digital image files. This chapter describes ways of playing, ripping, encoding, converting, and streaming audio files from the command line. As for digital images, the chapter provides many examples of using the convert command for resizing, rotating, converting, writing on, and otherwise manipulating those images.