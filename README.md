![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg)



# ANTONalog -- A ttihp0p3 (Tiny Tapeout IHP) test project 

Anton's Analog experiment (analog VGA generator) on Tiny Tapeout IHP.

This was submitted to [TTIHP0p3](https://app.tinytapeout.com/shuttles/ttihp0p3), and the specific commit workflow was: https://github.com/algofoogle/ttihp0p3-antonalog/actions/runs/15096423059

- [Read the documentation for this project](docs/info.md)


# Outstanding

I had these problems at the time of submission, but I believe they've now been resolved:

*   Originally I didn't complete LVS, due to 2 main issues:
    *   `rhigh` extraction seemed to have problems. I don't recall whether it was because of a missing layer (and hence a real problem, which we fixed before final shuttle acceptance) or possibly because the resistor is not understood by netgen to be symmetrical (so pin matching fails?); and
    *   `sg13g2_tiehi` had a problem with Magic extraction (and/or Netgen LVS). It was possible to hack the cell in the GDS so that Magic understood it, but the underlying problem has since been fixed in the PDK.
*   No simulation was done (though the Verilog was mostly tested in preparing TT08).
    *   I was able to get this to work after sorting out the extraction issues above, and I believe I have some simulation results that confirm expected outputs.


## What is Tiny Tapeout?

Tiny Tapeout is an educational project that aims to make it easier and cheaper than ever to get your digital designs manufactured on a real chip.

To learn more and get started, visit https://tinytapeout.com.


## Analog projects

For TT analog specifications and instructions, see the [analog specs page](https://tinytapeout.com/specs/analog/).


## Resources

- [FAQ](https://tinytapeout.com/faq/)
- [Digital design lessons](https://tinytapeout.com/digital_design/)
- [Learn how semiconductors work](https://tinytapeout.com/siliwiz/)
- [Join the community](https://tinytapeout.com/discord)

