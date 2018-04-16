This class provides utilities for reading CRIWare's CPK format

## Properties

- `struct EmbeddedFile` - Used to represent a file embedded in a CPK archive

  #### Properties:
  <details>
	  <summary>Click to expand</summary>
      <table>
          <tbody>
              <tr>
                  <td align="right">QString</td>
                  <td>origin</td>
                  <td>Where the file information was read from (ex.: <code>TOC </code>)</td>
              </tr>
		      <tr>
		          <td align="right">QString</td>
		    	  <td>name</td>
		    	  <td>The filename</td>
	    	  </tr>
	    	  <tr>
		          <td align="right">QString</td>
		    	  <td>path</td>
		    	  <td>The path of the file relative to the archive root</td>
		      </tr>
		      <tr>
		          <td align="right">QString</td>
		    	  <td>userString</td>
		    	  <td>If present a string with additional information about the file</td>
		      </tr>
		      <tr>
		          <td align="right">qint64</td>
		    	  <td>offset</td>
		    	  <td>The offset of the file relative to the start of the files section. Add this to <code>extraOffset</code> to get the absolute offset</td>
		      </tr>
		      <tr>
		          <td align="right">qint64</td>
		    	  <td>extraOffset</td>
		    	  <td>The offset of the first file relative to the start of the file</td>
		      </tr>
		      <tr>
		          <td align="right">qint64</td>
		    	  <td>size</td>
		    	  <td>The size of the file in it's embedded state</td>
		      </tr>
	    	  <tr>
		          <td align="right">qint64</td>
		    	  <td>extractedSize</td>
	    		  <td>The size of the file when it's extracted</td>
	    	  </tr>
	    	  <tr>
	    	      <td align="right">quint32</td>
	    		  <td>id</td>
	    		  <td>The file's identifier</td>
	    	  </tr>
    		  <tr>
	    	      <td align="right">QString</td>
    			  <td>localDir</td>
    			  <td>This value is usually the same as <code>path</code></td>
    		  </tr>
    		  <tr>
    		      <td align="right">quint64</td>
    			  <td>updateDateTime</td>
    			  <td>The timestamp of the last time the file was updates (probably?)</td>
    		  </tr>
          </tbody>
      </table>
  </details>

## Public members

<details>
    <summary>Click to expand</summary>
	<table>
	    <tbody>
		    <tr>
				<td align="right">bool</td>
				<td>isPak() const</td>
				<td>Returns <code>true</code> if the file is a CPK archive. If this returns false it's a USM video file</td>
			</tr>
			<tr>
				<td align="right">const QVector&lt;EmbeddedFile&gt;&</td>
				<td>getFiles() const</td>
				<td>Returns a <code>QVector</code> containing all found files</td>
			</tr>
			<tr>
				<td align="right">QByteArray</td>
				<td>extractFileAt(qint64 index)</td>
				<td>Reads (and decompresses if compressed) the file at index <code>index</code> in the vector returned by <code>getFiles()</code></td>
			</tr>
                        <tr>
                                <td align="right">bool</td>
                                <td>extractFileTo(qint64 index, QIODevice* device)</td>
                                <td>Reads (and decompresses if applicable) the file at index <code>index</code> to the device <code>device</device>.</td>
                        </tr>
		</tbody>
	</table>
</details>

<hr>

## Details

The NaoCRIWareReader class can read CPK archives (USM video files are WIP), decompress data compressed with the CRILAYLA compression, and extract the archives.