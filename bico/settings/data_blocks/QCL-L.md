# QCL-L

Aerodyne QCLAS of Empa for N2O, CO2 and H2O at CH-LAE, setup period `2005_3` (11 October to 12 November 2005).
The campaign is described in Eugster et al. (2007), Biogeosciences 4, 927-939,
https://doi.org/10.5194/bg-4-927-2007.

## Variables

- DATA_SIZE ... number of bytes in the QCL record (2 = missing, 14 = available)
- STATUS_CODE ... status of the QCL record and the extension variant, one byte
    - High nibble: VARIANT of the extension (Table 2 of [sonicread.pdf](../../../docs/sonicread_20190503.pdf)).
      bico reads the bits from the most significant bit, so this is `bit_pos_start` 0 to 4.
    - Low nibble: STATUS (`bit_pos_start` 4 to 8), from ```extdata.h```:
        - 0 ... QCL_STATUS_OK: a new QCL value
        - 1 ... QCL_OLD_DATA_USED: the previous QCL value is repeated, because the QCL is slower than the 20 Hz sonic
        - 2 ... QCL_DID_NOT_RESPOND
        - 8 ... QCL_DATA_MISSING (octal 0010)
    - CH-LAE 2005: variant 0. The QCL sent 5 Hz, so three of four records have status 1. Status 8 marks the
      calibration of about 50 s at each half-hour mark.
- N2O ... N2O mole fraction, nmol mol-1
- CO2 ... CO2 mole fraction, umol mol-1. **Measured on the 13CO2 line (2242.90 cm-1), not on 12CO2, and not
  calibrated for CO2.** The level drifts by up to 36 umol mol-1 against the LI-7500. The QCL documentation
  (qcldoc_20200515.pdf, p5, folder `/docs`) also says that a wrong absorption line was chosen.
- H2O ... H2O mole fraction, mmol mol-1

The values are probably **not** dry mole fractions: the sample air was not dried, and the H2O was not used to
convert them (Eugster et al. 2007). Up to 2026-12-18, the variables were named N2O_DRY, CO2_DRY and H2O_DRY,
and CO2 and H2O were in nmol mol-1.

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

# Details

- This is QCL version 1, variant 0 of Table 3 in sonicread.pdf (see folder `/docs`).
- The QCL was connected on 30 September 2005, 11:58. Until 11 October 2005, 11:38, the files contain a second copy of
  the LI-7500 record in place of the QCL data (block `QCL-L2`).
- Valid data at CH-LAE: 12 October 2005 08:55 to 4 November 2005. From 5 November the block has no valid values; on
  11 November it is empty.
