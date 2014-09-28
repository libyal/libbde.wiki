libbde is a library to access the BitLocker Drive Encryption (BDE) format. BitLocker Drive Encryption (BDE) is a volume-based encryption method used by Microsoft Windows. The BDE format is used by Windows, as of Vista, to encrypt data on a storage media volume.

Supported BDE formats:
* BitLocker Windows Vista
* BitLocker Windows 7 
* BitLocker Windows 8 (Consumer Preview)
* BitLocker To Go

Supported protection methods:
* clear key
* password
* recovery password
* start-up key
* FKEV and/or TWEAK key data

Additional features:
* support for partial encrypted volumes
* zeros out the BDE metadata, matches behavior seen on Windows

Work in progress:
* Dokan library support
* Multi-threading support

For more information see:
* [How to build from source](https://github.com/libyal/libbde/wiki/Building)
* [Downloads](https://googledrive.com/host/0B3fBvzttpiiSX2VCRk16TnpDd0U/)

# External links
* [Wikipedia article on BitLocker](http://en.wikipedia.org/wiki/BitLocker)
* [Forensics Wiki article on BitLocker](http://www.forensicswiki.org/wiki/BitLocker_Disk_Encryption)