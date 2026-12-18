# QCL-L2

**This block holds no QCL data.** At CH-LAE, setup period `2005_2` (30 September to 11 October 2005), the place of
the QCL record holds a second copy of the LI-7500 record. The field notebook says the same: until
2005-10-11 11:38 the files contain the IRGA data twice instead of the QCL data.

The block therefore has the layout of `IRGA75-A`. Its variables carry the prefix `IRGA75_COPY_`, so that nobody
reads them as QCL data.

## Evidence

- The block has 16 bytes, the size of the `IRGA75-A` record. Its DATA_SIZE byte is 16 and its status byte is 0.
- In 2000 of 2000 test records of 2005-10-01, the 14 bytes after the first two are the same as the LI-7500
  record of the same line: GA_DIAG_CODE, H2O_CONC, CO2_CONC, T_BOX, PRESS_BOX and COOLER_V.

## Variables

The same as in `IRGA75-A`, with the prefix `IRGA75_COPY_`. The bit map of the diagnostic byte is not decoded;
use the `IRGA75-A` block of the same file.

## History

Up to 2026-12-18, this block read 2 + 4 + 4 + 4 + 2 bytes as `_MAYBE_N2O_DRY`, `_MAYBE_CO2_DRY`,
`_MAYBE_H2O_DRY` and `_MAYBE_DUMMY`, on the assumption of a QCL record with 2 extra bytes. These values are
bytes of the LI-7500 record. For example, `_MAYBE_DUMMY` was the cooler voltage of the LI-7500 times 10000.

## BICO Settings

- For an explanation of the different variable property settings, please see ```_help_bico_settings.md```.

*Before BICO, the binary conversion was done in FCT FluxCalcTool:*

- Old data block in FCT: data_block_qcl_ver1_var0
- FCT Source code: --> https://gitlab.ethz.ch/holukas/fct-flux-calculation-tool

## Binary info

- B...unsigned char, integer, 1 Byte
- h...short integer, 2 Bytes
- ">"...big-endian, MSB most-significant Byte at lowest address
  Big-endian systems store the most significant byte of a word in the smallest address
- --> https://docs.python.org/3/library/struct.html
- --> https://docs.python.org/3.1/library/struct.html#format-characters
