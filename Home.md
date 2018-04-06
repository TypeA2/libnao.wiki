Welcome to the libnao wiki! Here you'll find the documentation on the various functions libnao provides.

### [LibNao namespace](LibNao-namespace)
- [Utils namespace](/TypeA2/libnao/wiki/LibNao%3A%3AUtils-namespace) - Miscellaneous utility functions.
- [Steam namespace](/TypeA2/libnao/wiki/LibNao%3A%3ASteam-namespace) - Utility functions related to Steam specifically.

### Classes
- [NaoFileReader](NaoFileReader) - A file reader class that can be initialised with either an existing `QIODevice*` or a string, which will provide the means to read data, integers and strings, among other functions.
  - [NaoCRIWareReader](NaoCRIWareReader) - Subclass of [NaoFileReader](), this class will read and extract CPK archives and USM video.