# Ideas and such

## header1
      5: "PAPUP"
      1: version uint8
     16: uuuuuuuuiiiidddd
      2: page uint16
      2: pages uint16
      2: blocks uint16
      2: columns uint16
    ---------------------
     30: TOTAL

## header2
      1: redundancy uint8
      1: compression uint8
      1: encryption uint8
      8: tttttttt 64 bit timestamp
      4: body size (bytes) uint32
    1+X: nFname
    2+X: nnComment