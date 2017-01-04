# Ideas and such

## header1 - page header
`PAPUP Version 0 - UUID: 46e1f803-12ba-4681-8a6e-4176ca24ea7e - Page: 1/3 - Blocks: 384 - Columns: 16`

`PAPUP Version %d - UUID: %s - Page: %d/%d - Blocks: %d - Columns: %d`

      5: "PAPUP"
      1: version uint8
     16: uuuuuuuuiiiidddd
      2: page uint16
      2: pages uint16
      2: blocks uint16
      2: columns uint16
    ---------------------
     30: TOTAL

## header2 - payload header
    
    Payload size: 5412548
    Redundancy: 3, ReedSolomon(255, 192)
    Compression: 1, BZIP2(9)
    Encryption: 0, None

      8: payload size (bytes) uint32
      1: redundancy uint8
      1: padding uint8
      1: compression uint8
      1: encryption uint8
    -----------------------------
      11: TOTAL

## header3/4 - clear/crypt header
    1+X: nFname
    2+X: nnComment
    1+X: MIME-Type
     20: sha1 ??
      8: timestamp


    +-------+-------+--------+--------+-----------+
    | h1    | h2    | h3     | h4     | content   |
    +-RS1---+-RS2---+-RS-PL-----------------------+
                             +-crypt--------------+
                                      +-compress--+
