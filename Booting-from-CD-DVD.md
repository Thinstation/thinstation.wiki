A very easy way to boot Thinstation is by writing CDs or DVDs.

## Pros and Cons
**Pro:** almost no setup required; reliable boot process

**Con:** tedious process of (erasing and) writing an optical medium; does not scale (work well for lots of thin clients)

## How to
Set `param bootimages "iso"` in `build.conf` and rebuild Thinstation. Then fetch the  [ISO](https://en.wikipedia.org/wiki/ISO_9660) image file `thinstation.iso` from the subdirectory `build/boot-images/iso`  of you build environment and write it onto a CD or a DVD using any available CD/DVD writing application.
