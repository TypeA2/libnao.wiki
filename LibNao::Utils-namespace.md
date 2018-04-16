This namespace contains miscellaneous utility functions.

- `QStringList getSupportedExtensions()`

  Returns a `QStringList` of all file extension supported by libnao.

- `bool isFileSupported(QString file)`

  `bool isFileSupported(QUrl file)`

  Returns whether the supplied file is supported by libnao. Currently this only checks for the supported extensions, but more is to come.

- `FileType getFileType(QString file)`
  
  `FileType getFileType(QUrl file)`

  This functions checks the fourCC of the supplied file and returns the corresponding `FileType`

- `QString getShortSize(quint64 size, bool bits = false)`
  
  Returns a string representation of the given size in the correct magnitude, with up to 3 decimal places, according to the [IEC format](https://en.wikipedia.org/wiki/ISO/IEC_80000). If `bits` is `true` the result will use `bits` as a suffix instead of `B`.

- `QString getShortTime(double time)`

  Returns a string representation of the given duration `time` in seconds, formatted as `hh:mm:ss.msec`.

- `QString sanitizeFileName(QString fname)`

  Replaces any invalid characters in `fname` with `_` and returns the result.

  (I'm looking at you, Platinum Games, for having `:` in your filenames)