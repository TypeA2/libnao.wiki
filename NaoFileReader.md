This class provides lots of utilities for reading data from files, and some static functions.

## Public Members

<details>
	<summary>Click to expand</summary>
	<table>
		<tbody>
			<tr>
				<td align="right">&nbsp;</td>
				<td>
					<a href="#constructor-1">NaoFileReader</a>(
					QString infile)
				</td>
			</tr>
			<tr>
				<td align="right">&nbsp;</td>
				<td>
					<a href="#constructor-2">NaoFileReader</a>
					(QIODevice* device)
				</td>
			</tr>
			<tr>
				<td align="right">QString</td>
				<td>
					<a href="#getfilename">getFileName</a>
					() const
				</td>
			</tr>
			<tr>
				<td align="right">QIODevice*</td>
				<td>
					<a href="#getdevice">getDevice</a>
					() const
				</td>
			</tr>
			<tr>
				<td align="right">QString</td>
				<td>
					<a href="#fourcc">fourCC</a>
					() const
				</td>
			</tr>
			<tr>
				<td align="right">qint64</td>
				<td>
					<a href="#pos">pos</a>
					() const
				</td>
			</tr>
			<tr>
				<td align="right">QByteAray</td>
				<td>
					<a href="#read">read</a>
					(qint64 n)
				</td>
			</tr>
			<tr>
				<td align="right">bool</td>
				<td>
					<a href="#seekrel">seekRel</a>
					(qint64 p)
				</td>
			</tr>
			<tr>
				<td align="right">bool</td>
				<td>
					<a href="#seek">seek</a>
					(qint64 p)
				</td>
			</tr>
			<tr>
				<td align="right">quint8</td>
				<td>
					<a href="#readuchar">readUChar</a>
					()
				</td>
			</tr>
			<tr>
				<td align="right">qint8</td>
				<td>
				<a href="#readchar">readChar</a>
				()
			</td>
			</tr>
			<tr>
				<td align="right">quint16</td>
				<td>
					<a href="#readushortle">readUShortLE</a>
					()
				</td>
			</tr>
			<tr>
				<td align="right">quint16</td>
				<td>
					<a href="#readushortbe">readUShortBE</a>
					()
				</td>
			</tr>
			<tr>
				<td align="right">qint16</td>
				<td>
					<a href="#readshortle">readShortLE</a>
					()
				</td>
			</tr>
			<tr>
				<td align="right">qint16</td>
				<td>
					<a href="#readshortbe">readShortBE</a>
					()
				</td>
			</tr>
			<tr>
				<td align="right">quint32</td>
				<td>
					<a href="#readuintle">readUIntLE</a>
					()
				</td>
			</tr>
			<tr>
				<td align="right">quint32</td>
				<td>
					<a href="#readuintbe">readUIntBE</a>
					()
				</td>
			</tr>
			<tr>
				<td align="right">qint32</td>
				<td>
					<a href="#readintle">readIntLE</a>
					()
				</td>
			</tr>
			<tr>
				<td align="right">qint32</td>
				<td>
					<a href="#readintbe">readIntBE</a>
					()
				</td>
			</tr>
			<tr>
				<td align="right">quint64</td>
				<td>
					<a href="#readulongle">readULongLE</a>
					()
				</td>
			</tr>
			<tr>
				<td align="right">quint64</td>
				<td>
					<a href="#readulongbe">readULongBE</a>
					()
				</td>
			</tr>
			<tr>
				<td align="right">qint64</td>
				<td>
					<a href="#readlongle">readLongLE</a>
					()
				</td>
			</tr>
			<tr>
				<td align="right">qint64</td>
				<td>
					<a href="#readlongbe">readLongBE</a>
					()
				</td>
			</tr>
			<tr>
				<td align="right">float</td>
				<td>
					<a href="#readfloatle">readFloatLE</a>
					()
				</td>
			</tr>
			<tr>
				<td align="right">float</td>
				<td>
					<a href="#readfloatbe">readFloatBE</a>
					()
				</td>
			</tr>
			<tr>
				<td align="right">double</td>
				<td>
					<a href="#readdoublele">readDoubleLE</a>
					()
				</td>
			</tr>
			<tr>
				<td align="right">double</td>
				<td>
					<a href="#readdoublebe">readDoubleBE</a>
					()
				</td>
			</tr>
			<tr>
				<td align="right">QString</td>
				<td>
					<a href="#readstring">readString</a>
					()
				</td>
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
				<td>
					<a href="#readushortle-s1">readUShortLE</a>
					(char b[2])
				</td>
			</tr>
			<tr>
				<td align="right">quint16</td>
				<td>
					<a href="#readushortle-s2">readUShortLE</a>
					(uchar b[2])
				</td>
			</tr>
			<tr>
				<td align="right">quint16</td>
				<td>
					<a href="#readushortbe-s1">readUShortBE</a>
					(char b[2])
				</td>
			</tr>
			<tr>
				<td align="right">quint16</td>
				<td>
					<a href="#readushortbe-s2">readUShortBE</a>
					(uchar b[2])
				</td>
			</tr>
			<tr>
				<td align="right">qint16</td>
				<td>
					<a href="#readshortle-s1">readShortLE</a>
					(char b[2])
				</td>
			</tr>
			<tr>
				<td align="right">qint16</td>
				<td>
					<a href="#readshortle-s2">readShortLE</a>
					(uchar b[2])
				</td>
			</tr>
			<tr>
				<td align="right">qint16</td>
				<td>
					<a href="#readshortBe-s1">readShortBE</a>
					(char b[2])
				</td>
			</tr>
			<tr>
				<td align="right">qint16</td>
				<td>
					<a href="#readshortBe-s2">readShortBE</a>
					(uchar b[2])
				</td>
			</tr>
			<tr>
				<td align="right">quint32</td>
				<td>
					<a href="#readuintle-s1">readUIntLE</a>
					(char b[4])
				</td>
			</tr>
			<tr>
				<td align="right">quint32</td>
				<td>
					<a href="#readuintle-s2">readUIntLE</a>
					(uchar b[4])
				</td>
			</tr>
			<tr>
				<td align="right">quint32</td>
				<td>
					<a href="#readuintbe-s1">readUIntBE</a>
					(char b[4])
				</td>
			</tr>
			<tr>
				<td align="right">quint32</td>
				<td>
					<a href="#readuintbe-s2">readUIntBE</a>
					(uchar b[4])
				</td>
			</tr>
			<tr>
				<td align="right">qint32</td>
				<td>
					<a href="#readintle-s1">readIntLE</a>
					(char b[4])
				</td>
			</tr>
			<tr>
				<td align="right">qint32</td>
				<td>
					<a href="#readintle-s2">readIntLE</a>
					(uchar b[4])
				</td>
			</tr>
			<tr>
				<td align="right">qint32</td>
				<td>
					<a href="#readintbe-s1">readIntBE</a>
					(char b[4])
				</td>
			</tr>
			<tr>
				<td align="right">qint32</td>
				<td>
					<a href="#readintbe-s2">readIntBE</a>
					(uchar b[4])
				</td>
			</tr>
			<tr>
				<td align="right">quint64</td>
				<td>
					<a href="#readulongle-s1">readULongLE</a>
					(char b[8])
				</td>
			</tr>
			<tr>
				<td align="right">quint64</td>
				<td>
					<a href="#readulongle-s2">readULongLE</a>
					(uchar b[8])
				</td>
			</tr>
			<tr>
				<td align="right">quint64</td>
				<td>
					<a href="#readulongbe-s1">readULongBE</a>
					(char b[8])
				</td>
			</tr>
			<tr>
				<td align="right">quint64</td>
				<td>
					<a href="#readulongbe-s2">readULongBE</a>
					(uchar b[8])
				</td>
			</tr>
			<tr>
				<td align="right">qint64</td>
				<td>
					<a href="#readlongle-s1">readLongLE</a>
					(char b[8])
				</td>
			</tr>
			<tr>
				<td align="right">qint64</td>
				<td>
					<a href="#readlongle-s2">readLongLE</a>
					(uchar b[8])
				</td>
			</tr>
			<tr>
				<td align="right">qint64</td>
				<td>
					<a href="#readlongbe-s1">readLongBE</a>
					(char b[8])
				</td>
			</tr>
			<tr>
				<td align="right">qint64</td>
				<td>
					<a href="#readlongbe-s2">readLongBE</a>
					(uchar b[8])
				</td>
			</tr>
			<tr>
				<td align="right">float</td>
				<td>
					<a href="#readfloatle-s1">readFloatLE</a>
					(char b[4])
				</td>
			</tr>
			<tr>
				<td align="right">float</td>
				<td>
					<a href="#readfloatle-s2">readFloatLE</a>
					(uchar b[4])
				</td>
			</tr>
			<tr>
				<td align="right">float</td>
				<td>
					<a href="#readfloatbe-s1">readFloatBE</a>
					(char b[4])
				</td>
			</tr>
			<tr>
				<td align="right">float</td>
				<td>
					<a href="#readfloatbe-s2">readFloatBE</a>
					(uchar b[4])
				</td>
			</tr>
			<tr>
				<td align="right">double</td>
				<td>
					<a href="#readdoublele-s1">readDoubleLE</a>
					(char b[8])
				</td>
			</tr>
			<tr>
				<td align="right">double</td>
				<td>
					<a href="#readdoublele-s2">readDoubleLE</a>
					(uchar b[8])
				</td>
			</tr>
			<tr>
				<td align="right">double</td>
				<td>
					<a href="#readdoublebe-s1">readDoubleBE</a>
					(char b[8])
				</td>
			</tr>
			<tr>
				<td align="right">double</td>
				<td>
					<a href="#readdoublebe-s2">readDoubleBE</a>
					(uchar b[8])
				</td>
			</tr>
		</tbody>
	</table>
</details>

<hr>

## Description

The NaoFileReader class provides various functions to read files. Most importantly, it adds the option to seek in the file relative to the current position, read strings (up to the first `\0` character), and functions to read signed and unsigned integers from 8 to 64 bits and `float` and `double` in little-endian and big-endian. The latter also have static variants to read from `char` and `uchar` arrays.

<hr>

<h3 id="constructor-1">NaoFileReader::NaoFileReader(QString infile)</h1>

Constructs a NaoFileReader from the given input file.

<br>

<h3 id="constructor-2">NaoFileReader::NaoFileReader(QIODevice* device)</h1>

Constructs a NaoFileReader from the given input device.