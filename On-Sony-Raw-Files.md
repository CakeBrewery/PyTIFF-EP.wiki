From user edhannon on [dpreview](https://www.dpreview.com/forums/thread/4172890#forum-post-59739416):

"The following differences in Sony files from others had been giving me trouble:

* Normally TIFF tag 0x103 tells one how file is compressed.  But Sony Raw File Type is stored in an undocumented TIFF tag 0x7000 (0 = uncompressed 14-bit, 1 = uncompressed 12-bit, 2 = Sony lossy compression, 3 = Sony lossless compression).  Sony type 0 is reported as TIFF compression type 1.  However the rest are all reported as type 32767.  
* Sony Raw Type 0 (unpacked) uses little endian byte order in meta data but big endian in raw data.  
* Sony Raw File type uses difference/Huffman coding like most other raw formats.  However, pixel order is by columns rathe than by rows and start at top right rather than top left.  
* Sony Raw File Type 2 contains 11 bits of raw data.  Both dcraw and DNG Converter expand this to 12 bits resulting in only even ADU values.  
* dcraw ignores the last 4 rows of DSLR-A350 (type 3)."  
<sup>[1]</sup>

[1] [https://www.dpreview.com/forums/thread/4172890#forum-post-59739416](https://www.dpreview.com/forums/thread/4172890#forum-post-59739416)