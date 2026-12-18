# QCL-ISO

Aerodyne QCLAS for the CO2 isotopologues at CH-LAE, 16 May to 17 June 2008 (setup periods `2008_2` and
`2008_3`). The campaign is described in Sturm, Eugster and Knohl (2012), Agricultural and Forest Meteorology 152,
73-82, https://doi.org/10.1016/j.agrformet.2011.09.007.

## Variables

- DATA_SIZE ... number of bytes in the QCL record (2 = missing, 26 = available)
- STATUS_CODE ... status of the QCL record and the extension variant, one byte
    - High nibble: VARIANT of the extension (Table 2 of [sonicread.pdf](../../../docs/sonicread_20190503.pdf)).
      bico reads the bits from the most significant bit, so this is `bit_pos_start` 0 to 4.
    - Low nibble: STATUS (`bit_pos_start` 4 to 8), from ```extdata.h```:
        - 0 ... QCL_STATUS_OK: a new QCL value
        - 1 ... QCL_OLD_DATA_USED: the previous QCL value is repeated, because the QCL is slower than the 20 Hz sonic
        - 2 ... QCL_DID_NOT_RESPOND
        - 8 ... QCL_DATA_MISSING (octal 0010)
    - CH-LAE 2008: STATUS_CODE is 32 or 33 (variant 2, status 0 or 1). The QCL sent 10 Hz, so every second record
      has status 1.
- 12C16O18O, 12C16O2, 13C16O2 ... mole fractions of the isotopologues from the spectral fit, not calibrated,
  umol mol-1. The rare isotopologues are scaled by their natural abundance, so all three read near the total CO2.
- CO2_CALIBRATED ... total CO2, calibrated every hour on the WMO scale, umol mol-1. The sample air was dried
  (membrane drier), so this is a dry mole fraction.
- d13C, d18O ... delta values of CO2, permil (VPDB-CO2 scale)

## Scaling

The QCL sends integers. The gains give the units above:

| Variable | Raw value (example) | Gain | Offset | Value |
|---|---|---|---|---|
| 12C16O2 | 396740 | 1000 | 0 | 396.7 umol mol-1 |
| CO2_CALIBRATED | 3885480 | 10000 | 0 | 388.5 umol mol-1 |
| d13C | 9910719 | 10000 | 1000 | -8.93 permil |
| d18O | 10004360 | 10000 | 1000 | +0.44 permil |

The factors of d13C and d18O follow from the values: they give plausible atmospheric values. They are not
documented in the QCL software. Up to 2026-12-18, all variables had gain 1, the unit `nmol+1 mol-1` and the
`datablock` key `QCL-L2`. The converted files of that time therefore name the columns `[QCL-L2]`.

## BICO Settings

- For an explanation of the different variable property settings, please see ```_help_bico_settings.md```.

*Before BICO, the binary conversion was done in FCT FluxCalcTool:*

- Old data block in FCT: data_block_qcl_ver1_var2
- FCT Source code: --> https://gitlab.ethz.ch/holukas/fct-flux-calculation-tool

## Binary info

- B...unsigned char, integer, 1 Byte
- h...short integer, 2 Bytes
- ">"...big-endian, MSB most-significant Byte at lowest address
  Big-endian systems store the most significant byte of a word in the smallest address
- --> https://docs.python.org/3/library/struct.html
- --> https://docs.python.org/3.1/library/struct.html#format-characters

# Details

- Columns documented in the script `qcl.c` of the QCL data acquisition program `qclread`:
  > V 1.04, 16.05.2008: new mode to add three more numbers to the
    QCL with 12C16O18O, 12C16O2, and 13C16O2: 12CO2 calib, d13C, d18O
  > V 1.03, 23.08.2007: modification to be ready for the newest QCL
   campaign with EMPA to measure 12C16O18O, 12C16O2, and 13C16O2
- This is QCL version 1, variant 2 of Table 3 in sonicread.pdf (see folder `/docs`). The variant in the
  STATUS_CODE of the CH-LAE files is 2.
- Valid data at CH-LAE: 16 May 2008 17:52 to 17 June 2008. In `2008_3` (to 30 June 2008) the block is empty.
