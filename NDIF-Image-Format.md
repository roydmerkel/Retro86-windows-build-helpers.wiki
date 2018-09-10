NDIF research
* NDIF resource fork:
   * Resource type "bcem":
      * data format
         * 4 bytes - mystery
         * 1 byte - volume name length (maximum 27 -- 0x1b)
         * 27 bytes - volume name
         * 36 bytes - mystery (volume name? disk copy 4.2 format uses 63 byte name)
         * 4 bytes - mystery
         * 8 bytes - mystery
         * 4 bytes - image CRC
         * 116 bytes - mystery
      * resource name = volume name
   * Resource type "STR ":
      * "Disk Copy"
   * Resource type "vers":
      * mystery
      * image type string - TODO, what is this? example: "OS HFS 1.4 MB"
      * image CRC - example: "image CRC: $0728518D"
