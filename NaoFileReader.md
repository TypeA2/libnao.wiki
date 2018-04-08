This class provides lots of utilities for reading data from files, and some static functions.

## Public Members

<details>
    <summary>Click to expand</summary>
    <table>
        <tbody>
            <tr>
                <td align="right">&nbsp;</td>
                <td>NaoFileReader(QString infile)</td>
                <td>Constructor from a file path</td>
            </tr>
            <tr>
                <td align="right">&nbsp;</td>
                <td>NaoFileReader(QIODevice* device, QString filename = QString())</td>
                <td>Constructor from an existing <code>QIODevice*</code> with the possiblity for a specified filename</td>
            </tr>
            <tr>
                <td align="right">QString</td>
                <td>getFileName() const</td>
                <td>Returns the supplied filename</td>
            </tr>
            <tr>
                <td align="right">QIODevice*</td>
                <td>getDevice() const</td>
                <td>Returns the <code>QIODevice*</code> used by this instance of the class</td>
            </tr>
            <tr>
                <td align="right">QString</td>
                <td>fourCC() const</td>
                <td>Returns the first 4 bytes of the file as a string</td>
            </tr>
            <tr>
                <td align="right">qint64</td>
                <td>pos() const</td>
                <td>Returns the position of the file pointer relative to the start of the file</td>
            </tr>
            <tr>
                <td align="right">QByteAray</td>
                <td>read(qint64 n)</td>
                <td>Reads and returns <code>n</code> bytes</td>
            </tr>
            <tr>
                <td align="right">bool</td>
                <td>seekRel(qint64 p)</td>
                <td>Seeks relative to the current position. Seeks backwards if <code>p < 0</code> and forwards if <code>p > 0</code></code></td>
            </tr>
            <tr>
                <td align="right">bool</td>
                <td>seek(qint64 p)</td>
                <td>Seeks relative to the start of the file</td>
            </tr>
            <tr>
                <td align="right">quint8</td>
                <td>readUChar()</td>
                <td>Reads and returns an <code>unsigned char</code></td>
            </tr>
            <tr>
                <td align="right">qint8</td>
                <td>readChar()</td>
                <td>Reads and returns a <code>signed char</code></td>
            </tr>
            <tr>
                <td align="right">quint16</td>
                <td>readUShortLE()</td>
                <td>Reads and returns an <code>unsigned short</code> in little-endian</td>
            </tr>
            <tr>
                <td align="right">quint16</td>
                <td>readUShortBE()</td>
                <td>Reads and returns an <code>unsigned short</code> in little-endian</td>
            </tr>
            <tr>
                <td align="right">qint16</td>
                <td>readShortLE()</td>
                <td>Reads and returns a <code>short</code> in little-endian</td>
            </tr>
            <tr>
                <td align="right">qint16</td>
                <td>readShortBE()</td>
                <td>Reads and returns a <code>short</code> in big-endian</td>
            </tr>
            <tr>
                <td align="right">quint32</td>
                <td>readUIntLE()</td>
                <td>Reads and returns an <code>unsigned int</code> in little-endian</td>
            </tr>
            <tr>
                <td align="right">quint32</td>
                <td>readUIntBE()</td>
                <td>Reads and returns an <code>unsigned int</code> in big-endian</td>
            </tr>
            <tr>
                <td align="right">qint32</td>
                <td>readIntLE()</td>
                <td>Reads and returns a <code>int</code> in little-endian</td>
            </tr>
            <tr>
                <td align="right">qint32</td>
                <td>readIntBE()</td>
                <td>Reads and returns a <code>int</code> in big-endian</td>
            </tr>
            <tr>
                <td align="right">quint64</td>
                <td>readULongLE()</td>
                <td>Reads and returns an <code>unsigned long</code> in little-endian</td>
            </tr>
            <tr>
                <td align="right">quint64</td>
                <td>readULongBE()</td>
                <td>Reads and returns an <code>unsigned long</code> in big-endian</td>
            </tr>
            <tr>
                <td align="right">qint64</td>
                <td>readLongLE()</td>
                <td>Reads and returns a <code>long</code> in little-endian</td>
            </tr>
            <tr>
                <td align="right">qint64</td>
                <td>readLongBE()</td>
                <td>Reads and returns a <code>long</code> in big-endian</td>
            </tr>
            <tr>
                <td align="right">float</td>
                <td>readFloatLE()</td>
                <td>Reads and returns a <code>float</code> in little-endian</td>
            </tr>
            <tr>
                <td align="right">float</td>
                <td>readFloatBE()</td>
                <td>Reads and returns a <code>float</code> in big-endian</td>
            </tr>
            <tr>
                <td align="right">double</td>
                <td>readDoubleLE()</td>
                <td>Reads and returns a <code>double</code> in little-endian</td>
            </tr>
            <tr>
                <td align="right">double</td>
                <td>readDoubleBE()</td>
                <td>Reads and returns a <code>double</code> in big-endian</td>
            </tr>
            <tr>
                <td align="right">QString</td>
                <td>readString()</td>
                <td>Reads individuals <code>char</code>s up to and including the first <code>\0</code> character and returns the read byes as a string</td>
            </tr>
        </tbody>
    </table>
</details>

## Static Public Members

<details>
    <summary>Click to expand</summary>
    <table>
        <tbody>
            <tr>
                <td align="right">quint16</td>
                <td>readUShortLE(char b[2])</td>
                <td>Returns <code>b</code> as an <code>unsigned short</code> in little-endian</td>
            </tr>
            <tr>
                <td align="right">quint16</td>
                <td>readUShortLE(uchar b[2])</td>
                <td>Overlaod for <code>readUShortLE(char b[2])</code></td>
            </tr>
            <tr>
                <td align="right">quint16</td>
                <td>readUShortBE(char b[2])</td>
                <td>Returns <code>b</code> as an <code>unsigned short</code> in big-endian</td>
            </tr>
            <tr>
                <td align="right">quint16</td>
                <td>readUShortBE(uchar b[2])</td>
                <td>Overload for <code>readUShortBE(char b[2])</code></td>
            </tr>
            <tr>
                <td align="right">qint16</td>
                <td>readShortLE(char b[2])</td>
                <td>Returns <code>b</code> as a <code>short</code> in little-endian</td>
            </tr>
            <tr>
                <td align="right">qint16</td>
                <td>readShortLE(uchar b[2])</td>
                <td>Overload for <code>readShortLE(char b[2])</code></td>
            </tr>
            <tr>
                <td align="right">qint16</td>
                <td>readShortBE(char b[2])</td>
                <td>Returns <code>b</code> as a <code>short</code> in big-endian</td>
            </tr>
            <tr>
                <td align="right">qint16</td>
                <td>readShortBE(uchar b[2])</td>
                <td>Overload fo <code>readShortBE(char b[2])</code></td>
            </tr>
            <tr>
                <td align="right">quint32</td>
                <td>readUIntLE(char b[4])</td>
                <td>Returns <code>b</code> as an <code>unsigned int</code> in little-endian</td>
            </tr>
            <tr>
                <td align="right">quint32</td>
                <td>readUIntLE(uchar b[4])</td>
                <td>Overload for <code>readUIntLE(char b[4])</code></td>
            </tr>
            <tr>
                <td align="right">quint32</td>
                <td>readUIntBE(char b[4])</td>
                <td>Returns <code>b</code> as an <code>unsigned int</code> in big-endian</td>
            </tr>
            <tr>
                <td align="right">quint32</td>
                <td>readUIntBE(uchar b[4])</td>
                <td>Overload for <code>readUIntBE(char b[4])</code></td>
            </tr>
            <tr>
                <td align="right">qint32</td>
                <td>readIntLE(char b[4])</td>
                <td>Returns <code>b</code> as a <code>int</code> in little-endian</td>
            </tr>
            <tr>
                <td align="right">qint32</td>
                <td>readIntLE(uchar b[4])</td>
                <td>Overload for <code>readIntLE(char b[4])</code></td>
            </tr>
            <tr>
                <td align="right">qint32</td>
                <td>readIntBE(char b[4])</td>
                <td>Returns <code>b</code> as a <code>int</code> in big-endian</td>
            </tr>
            <tr>
                <td align="right">qint32</td>
                <td>readIntBE(uchar b[4])</td>
                <td>Overload for <code>readIntBE(char b[4])</code></td>
            </tr>
            <tr>
                <td align="right">quint64</td>
                <td>readULongLE(char b[8])</td>
                <td>Returns <code>b</code> as an <code>unsigned long</code> in little-endian</td>
            </tr>
            <tr>
                <td align="right">quint64</td>
                <td>readULongLE(uchar b[8])</td>
                <td>Overload for <code>readULongLE(char b[8])</code></td>
            </tr>
            <tr>
                <td align="right">quint64</td>
                <td>readULongBE(char b[8])</td>
                <td>Returns <code>b</code> as an <code>unsigned long</code> in big-endian</td>
            </tr>
            <tr>
                <td align="right">quint64</td>
                <td>readULongBE(uchar b[8])</td>
                <td>Overload for <code>readULongBE(char b[8])</code></td>
            </tr>
            <tr>
                <td align="right">qint64</td>
                <td>readLongLE(char b[8])</td>
                <td>Returns <code>b</code> as a <code>long</code> in little-endian</td>
            </tr>
            <tr>
                <td align="right">qint64</td>
                <td>readLongLE(uchar b[8])</td>
                <td>Overload for <code>readLongLE(char b[8])</code></td>
            </tr>
            <tr>
                <td align="right">qint64</td>
                <td>readLongBE(char b[8])</td>
                <td>Returns <code>b</code> as a <code>long</code> in big-endian</td>
            </tr>
            <tr>
                <td align="right">qint64</td>
                <td>readLongBE(uchar b[8])</td>
                <td>Overload for <code>readLongBE(char b[8])</code></td>
            </tr>
            <tr>
                <td align="right">float</td>
                <td>readFloatLE(char b[4])</td>
                <td>Returns <code>b</code> as a <code>float</code> in little-endian</td>
            </tr>
            <tr>
                <td align="right">float</td>
                <td>readFloatLE(uchar b[4])</td>
                <td>Overload for <code>readFloatLE(char b[4])</code></td>
            </tr>
            <tr>
                <td align="right">float</td>
                <td>readFloatBE(char b[4])</td>
                <td>Returns <code>b</code> as a <code>float</code> in big-endian</td>
            </tr>
            <tr>
                <td align="right">float</td>
                <td>readFloatBE(uchar b[4])</td>
                <td>Overload for <code>readFloatBE(char b[4])</code></td>
            </tr>
            <tr>
                <td align="right">double</td>
                <td>readDoubleLE(char b[8])</td>
                <td>Returns <code>b</code> as a <code>double</code> in little-endian</td>
            </tr>
            <tr>
                <td align="right">double</td>
                <td>readDoubleLE(uchar b[8])</td>
                <td>Overload for <code>readDoubleLE(char b[8])</code></td>
            </tr>
            <tr>
                <td align="right">double</td>
                <td>readDoubleBE(char b[8])</td>
                <td>Returns <code>b</code> as a <code>double</code> in big-endian</td>
            </tr>
            <tr>
                <td align="right">double</td>
                <td>readDoubleBE(uchar b[8])</td>
                <td>Overload for <code>readDoubleBE(char b[8])</code></td>
            </tr>
        </tbody>
    </table>
</details>

<hr>

## Description

The NaoFileReader class provides various functions to read files. The constructor takes either a `QString` as a filename or a `QIODevice*` as an input device, with the option to provide a filename.

For the reading of integers, the following sizes are used:

Name|Size (in bytes)
---:|---------------
char|1
short|2
int|4
long|8
float|4
double|8

These sizes are identical for the `unsigned` variants.

A `string` is an array of `char`s up to and including the first `\0` character.