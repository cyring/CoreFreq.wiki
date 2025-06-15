Q.: I've been asked why the DDR memory speed in [_CoreFreq_](https://github.com/cyring/CoreFreq) isn't as accurate as the RAM specified value ?

A.: The reason is that the specified speed is weighted by the estimated base clock frequency (BCLK).

----

* Let's start in BIOS with a default base clock of `100 MHz` and a DDR speed rated at `3600 MT/s`

![BIOS_BCLK_100_00MHz](https://github.com/user-attachments/assets/4bb0c9bd-d4e5-4d6e-8cbe-9da18ca27215)

* Now I'm slightly raising the BCLK from `100 MHz` to **`100.8750 MHz`**

  As shown in the below screenshot, you observe an overclocking of the Target CPU speed but also a Memory frequency increased to `3631 MT/s`

![BIOS_BCLK_100_875MHz](https://github.com/user-attachments/assets/ca982e33-c2ce-4f92-a44b-071ebacaa13c)

* Let's run _CoreFreq_ to check its estimation of the frequencies:

  You can read here a Memory Controller Bus Rate of `1800 MHz` (the specs value), weighted by a Base Clock of `100.866 MHz` which computes a Bus Speed of `1815 MHz` and thus a DDR Speed of `3631 MT/s`.  
  
![CoreFreq_BCLK](https://github.com/user-attachments/assets/3c43c6bc-b8ff-40e4-8d37-de1ca85ae969)

----

To conclude [_CoreFreq_](https://github.com/cyring/CoreFreq) is designed to match as its best the BIOS clock frequencies.


_Tips_
* If your DDR speed is not actually what you were expected then have a look in the BIOS for the "[Spread Spectrum](https://en.wikipedia.org/wiki/Spread_spectrum)" options to disable them.  
As result you should get a _pure_ `100` MHz Base Clock.
* Various BIOS performance settings may also alter the BCLK on your behalf. Disable them or set them to a standard value as specified by the Processor manufacturer.
