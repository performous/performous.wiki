Themes are a way to change the look of Performous without touching the
code. They are located in the data dir under `themes/` and can be
changed through the configuration menu.

## Making your own theme

To get started, just make a new folder under themes and start modifying
files found in the default theme. Performous will always revert back to
default theme if it doesn't find some file in a custom theme, so you
don't need to copy files that you are not modifying.

*Note:* The screen layouts in Performous might change in the future, so
you should be prepared to maintain your theme...

## Important Paths

### Linux

On Linux Performous will utilize paths conforming to the [XDG Base
Directory Specification][]. This means that Performous will utilize the
following list of environment variables to populate the relevant paths
for *user specific* data **in addition** to the system wide search
paths.

In the event that the corresponding variables are **not** set, the
default locations indicated in the [XDG Base Directory Specification][]
will be used.

| Performous Component    | XDG Environment Variable | XDG Default Value                       |
|-------------------------|--------------------------|-----------------------------------------|
| Configuration Directory | `XDG_CONFIG_HOME`        | `${HOME}/.config/performous`            |
| Data Directory          | `XDG_DATA_HOME`          | `${HOME}/.local/share/games/performous` |
| Cache Directory         | `XDG_CACHE_HOME`         | `${HOME}/.cache/performous`             |

Finally in addition to `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, and
`XDG_CACHE_HOME` a user specific search path can be constructed with the
respective variables `XDG_CONFIG_DIRS`, `XDG_DATA_DIRS`, and
`XDG_CACHE_DIRS`.

When doing development of a new theme one can set their own location
with an environment variable or use the default *user* location for
themes (e.g. `${HOME}/.local/share/games/performous/themes`).

### Tools and formats

Most of the images are in [SVG][] vector format. This allows resolution
independency as vector images can be scaled without loss of quality. In
theory, SVGs can be edited with a regular text editor as they are
[XML][], but you'll probably want to use a specialized drawing program,
such as [Inkscape][], which is free.

For dynamically modified text (e.g. song lyrics) text style (font, fill
and outline colors and position) are loaded from SVG. Performous may
override SVG positioning for elements that are animated or that are
aligned to screen borders to accommodate for different aspect ratios.

You should verify that your theme works properly in very tall and very
wide displays, over the range of aspect ratios supported by Perf

3d objects are in the simple [Wavefront Obj][] format, which almost any
3d modelling program can export. Just be careful with alignment and
normals so that your object appears the right way (especially Blender
has been found to mess up things easily). Only the most basic features
are supported.

### Notes

-   We ship all the fonts that we use together with Performous.
    Currently it is not possible to include fonts with themes.
-   You cannot use `text-anchor:middle` in `tspan` as a bug in the SVG
    rendering library, *librsvg*, causes a segfault/crash on Windows.
    (Tronic's note in 2013: is this still relevant to current versions?)
-   SVGs are rendered into PNG files and cached.  As of 57ad2fc7, there
    does not seem to be any mechanism to seeing if cached images are
    stale.  To update the cache, one must exit and restart Performous.
-   In the default theme the document size for `intro_*.svg` files (e.g.
    `intro_bg.svg`, `intro_configure.svg`, etc) is 1000px x 800px.
-   SVG images in the default theme were created with an old version of
    Inkscape.  When opening these images in a modern version of Inkscape
    users may encounter the following dialog window.  Testing of updated
    images utilizing 96 dots per inch (as opposed to the previously used
    90 dots per inch) does not seem to affect presentation of themes.
    It's assumed that this is a safe operation.

![inkscape-update-dialog](https://user-images.githubusercontent.com/57542/105615738-ad09c980-5d87-11eb-9d10-da730a0d1cc9.png)


  [Wavefront Obj]: https://en.wikipedia.org/wiki/Wavefront_.obj_file

[XDG Base Directory Specification]: https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html
[SVG]: http://en.wikipedia.org/wiki/Scalable_Vector_Graphics
[XML]: http://en.wikipedia.org/wiki/XML
[Inkscape]: http://www.inkscape.org/