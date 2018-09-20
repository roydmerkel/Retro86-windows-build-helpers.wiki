NDIF research
* NDIF resource fork:
   * Resource type "bcem":
      * rw image:
         * data format
            * 2 bytes - mystery, might be flags (read only and read/write images are 0x000a, where as read only compressed is 0x000b)
            * 2 bytes - mystery
            * 1 byte - volume name length (maximum 27 -- 0x1b)
            * 27 bytes - volume name
            * 36 bytes - mystery (volume name? disk copy 4.2 format uses 63 byte name)
            * 4 bytes - mystery
            * 8 bytes - mystery
            * 4 bytes - image CRC
            * 116 bytes - mystery
         * resource name = volume name
      * ro/comp image:
         * data format
            * 2 bytes - mystery
            * 1 byte - volume name length (maximum 27 -- 0x1b)
            * 27 bytes - volume name
            * 36 bytes - mystery (volume name? disk copy 4.2 format uses 63 byte name)
            * 4 bytes - mystery
            * 8 bytes - mystery
            * 4 bytes - image CRC
            * 52 bytes - mystery
            * 4 bytes - mystery (data header length?)
            * 8 bytes - mystery
            * ??? bytes - mystery
   * Resource type "STR ":
      * "Disk Copy"
   * Resource type "vers":
      * mystery
      * image type string - TODO, what is this? example: "OS HFS 1.4 MB"
      * image CRC - example: "image CRC: $0728518D"
   * data file
       * the data file has a header, no idea yet how to determine how big it is...
       * the data file has a 512 byte footer