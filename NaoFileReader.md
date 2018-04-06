This class provides lots of utilities for reading data from files, and some static functions.

Type | Member
----:|-------
&nbsp;|[NaoFileReader](#constructor-1)(QString infile)
&nbsp;|[NaoFileReader](#constructor-2)(QIODevice* device)
QString|[getFileName](#getFileName)() const
QIODevice*|[getDevice](#getDevice)() const

<hr>

## Description

The NaoFileReader class provides various functions to read files. Most importantly, it adds the option to seek in the file relative to the current position, read strings (up to the first `\0` character), and functions to read signed and unsigned integers from 8 to 64 bits and `float` and `double` in little-endian and big-endian. The latter also have static variants to read from `char` and `uchar` arrays.

<hr>

<h3 id="constructor-1">NaoFileReader::NaoFileReader(QString infile)</h1>

Constructs a NaoFileReader from the given input file.

<h3 id="constructor-2">NaoFileReader::NaoFileReader(QIODevice* device)</h1>

Constructs a NaoFileReader from the given input device.