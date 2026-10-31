# What PJA handles

## Modeled as images

**JPEG**
- baseline, extended and progressive, with Huffman or arithmetic coding
- 8 and 12 bits, any subsampling, restart markers
- the JPEGs inside a JPEG, each compressed as a JPEG of its own: EXIF
  thumbnails, the further images of an MPO (stereo pairs, panoramas),
  Ultra HDR gain maps
- lossless JPEG (SOF3), 2 to 16 bits, every predictor, point transforms,
  restarts
- the height given in a DNL segment
- the oddities real encoders leave: extra restart markers, EOB runs cut by
  the table, data after the end, a DRI with no restart markers, and
  refinement scans whose EOB runs end sooner than libjpeg's, as
  Photoshop's progressive JPEGs do (since 0.0.8)
- since 0.5.0, repaired and the repairs kept: restart markers numbered
  wrong (Second Nature's slide shows) and stray bytes between a scan and
  the next marker (Xara); since 0.5.2, a scan that ends before its last
  block, a download cut short included, read on as libjpeg
  does (kept only when smaller than as bytes); `pja a` says `repaired: ...`
- in 7-Zip (libpja), since 0.5.0: the JPEG tiles FlashPix, Picture It's and
  PhotoDraw's `.mix` and TIFF keep without their tables, given the tables
  their container keeps once; since 0.5.2, the standard tables when the
  container keeps none (Konica's Q-Photo `.kqp`, `.pic`)

**JPEG-LS**
- 2 to 16 bits, lossless and near-lossless, every interleave mode
- subsampled components (no interleave, or line interleave without
  restarts)

## As bytes

Anything else that starts like a JPEG still goes through, with a model
for raw bytes, and `pja a` says why (`as bytes: ...`). The JPEGs PJA does
not take as images:

- hierarchical JPEG (no encoder in use writes it)
- lossless JPEG with arithmetic coding (SOF11), or with subsampled
  components
- JPEG-LS with a point transform, or with subsampled components in sample
  interleave

A file that does not get smaller is stored as it is.

## Every case is checked

PJA keeps a file as an image only if it can rebuild it bit for bit from
what it decoded; otherwise it falls back to bytes. Tested on a corpus of
JPEGs of every kind, 151 photos, 244 arithmetic-coded JPEGs, 640 generated
ones, 12-bit and lossless sets, JPEG-LS photos, and 286 JPEGs taken out of
documents and archives.
