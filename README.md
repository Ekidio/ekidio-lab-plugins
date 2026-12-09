# EKIDIO LAB: free Audio Unit plugins for macOS

Five free plugins by [EKIDIO SOUND](https://ekidio.hu). Free to use, including in commercial productions.

| Plugin | What it does | Download |
|---|---|---|
| [SUBLIME](#sublime) | Deep, clean low end | [2.0.0](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/sublime-v2.0.0/EKIDIO-SOUND-SUBLIME-2.0.0.dmg) |
| [AIRTAPE](#airtape) | Silky air and presence | [1.0.0](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/airtape-v1.0.0/EKIDIO-SOUND-AIRTAPE-1.0.0.dmg) |
| [HARMOVOXON](#harmovoxon) | Real-time vocoder | [1.0.0](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/harmovoxon-v1.0.0/EKIDIO-SOUND-HARMOVOXON-1.0.0.dmg) |
| [CLEANEKI](#cleaneki) | Transparent mastering compressor | [2.7.2](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/cleaneki-v2.7.2/EKIDIO-SOUND-CLEANEKI-2.7.2.dmg) |
| [BERGA LITE](#berga-lite) | Tube enhancer | [0.26.0](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/bergalite-v0.26.0/BERGALITE-0.26.0.pkg) |

**Requirements:** macOS 11 or newer, Apple Silicon or Intel, an Audio Unit host such as Logic Pro.

## Install

1. Open the download and run the installer.
2. The installers are not notarized by Apple. If macOS cannot verify the developer, click **Done**, then open **System Settings → Privacy & Security** and click **Open Anyway**.
3. Restart your DAW. The plugins appear under **EKIDIO SOUND**.

To uninstall, delete the plugin's `.component` file from `/Library/Audio/Plug-Ins/Components`.

## SUBLIME

<img src="images/sublime.jpg" width="700" alt="The SUBLIME plugin panel">

**Deep, tight, clean low end.** Put SUBLIME on a kick, a bass or a whole mix and turn the big knob.

- **LOW END:** turn right for more weight, left to clean up a boomy track
- **PUNCH:** pick the frequency, up to 90 Hz. SUBLIME lifts the low end there and cuts the rumble below
- **HARMONIC:** narrow the boost until a single note sings, so you can tune a kick to the key of the song
- **LOW, HIGH, EXTREME:** three strengths, one click apart
- No added latency

Hear it: https://ekidio.hu/sublime/

Upgrading from 1.0? The controls are new, so set SUBLIME again in projects saved with the old version.

**[Download SUBLIME](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/sublime-v2.0.0/EKIDIO-SOUND-SUBLIME-2.0.0.dmg)**

## AIRTAPE

<img src="images/airtape.jpg" width="700" alt="The AIRTAPE plugin panel">

**Silky air and analog presence, without harsh highs.** AIRTAPE recreates a classic studio trick: using the encoder of a noise reduction unit "wrong" on purpose.

- **Two cartridges:** TYPE A for silky air, STRESSOR for more punch
- **HIGH and MID buttons:** open up the top end or bring the midrange forward
- **DRY, WET and COMP:** parallel mix and compression built in
- **EKI DRAWER:** fine-tune the low, mid and high frequencies and the input drive

Watch the demos: https://ekidio.hu/airtape/

**[Download AIRTAPE](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/airtape-v1.0.0/EKIDIO-SOUND-AIRTAPE-1.0.0.dmg)**

## HARMOVOXON

<img src="images/harmovoxon.jpg" width="700" alt="The HARMOVOXON plugin panel">

**Sing. Play chords. Become a choir.** A free real-time vocoder: your voice comes in through the side chain, your chords come from a MIDI keyboard or the ten built-in chord pads.

- **13 styles:** robot, choir, talk box, strings, brass, organ, angel and more
- **Up to four voices**, with glide between chords
- **EQ, echo and plate reverb** built in
- **30 presets**
- No added latency

How to load it in Logic Pro: on a software instrument track, choose **AU MIDI-controlled Effects → EKIDIO SOUND → HARMOVOXON**, then pick your vocal track as the side chain.

More: https://ekidio.hu/harmovoxon/

**[Download HARMOVOXON](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/harmovoxon-v1.0.0/EKIDIO-SOUND-HARMOVOXON-1.0.0.dmg)**

## CLEANEKI

<img src="images/cleaneki.jpg" width="700" alt="The CLEANEKI plugin panel">

**See your compression. Then trust it.** A transparent compressor for the mix bus and mastering that shows you exactly what it is doing.

- **TO EVEN:** shows the loudness you lost, so you can match levels and compare fairly
- **AUTO GAIN:** keeps the loudness for you
- **LEARN view:** freeze a hit from your own track and see where attack and release act
- **Guide rings** on the knobs show your signal against the threshold and the live gain reduction
- **Drawer:** Peak Crest, Release Peak, DELTA and four display colours
- Linked, dual or Mid/Side stereo, with 7 presets

More: https://ekidio.hu/p/cleaneki.html

**[Download CLEANEKI](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/cleaneki-v2.7.2/EKIDIO-SOUND-CLEANEKI-2.7.2.dmg)**

## BERGA LITE

<img src="images/bergalite.png" width="150" alt="The BERGA LITE plugin panel">

**The BERGA tube enhancer engine in a compact 500-series format.** Four knobs, richer sound in seconds.

- **BASS** and **HIGH:** enhance the bottom and the top
- **SURROUND:** a wider image
- **TUBE:** tube saturation, with its own meter

More: https://ekidio.hu/p/bergalite.html

Want full control? See the full [BERGA](https://ekidio.hu/p/berga.html).

**[Download BERGA LITE](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/bergalite-v0.26.0/BERGALITE-0.26.0.pkg)**

## More free plugins

The [EKIDIO SOUND Bundle](https://github.com/Ekidio/ekidio_sound_plugins) has 18 more plugins and an effect rack. To build your own plugin, try [PLUGTRIX FREE](https://github.com/Ekidio/plugtrix).

## License

Free to download and use. The source code is not included. See [LICENSE.md](LICENSE.md).
