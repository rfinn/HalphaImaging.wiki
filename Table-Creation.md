## Code

These codes don't require any input but must be run in the same directory as the required files. By default the codes to match to NSA use the entire NSA catalog, this can be changed to only use the shortened catalog made by ShrinkNSA.py by typing "--s" after the command (ex. "MatchYangToNSA.py --s")

* Program 1: CombineGroupYang.py
* Program 2: CompleteYang.py
* Program 3: ShrinkNSA.py
* Program 4: MatchYangToNSA.py
* Program 5: MatchSimardToNSA.py

## Required Files

We recommend creating a subdirectory containing all the files below to avoid clutter.

* SDSS7 (Yang Galaxy DR7 Data)
   * http://gax.shao.ac.cn/data/Group.html
* All "C" files in group_DR7 (Yang Group DR7 Data)
   * http://gax.shao.ac.cn/data/Group.html
* nsa_v0_1_2.fits (NSA Data)
   * http://www.nsatlas.org/data
* asu.fit (Simard Data)
   1. http://vizier.cfa.harvard.edu/viz-bin/VizieR?-source=J/ApJS/196/11
   2. Check all boxes and click "Join selected tables"
   3. Scroll down and check "ALL col" then uncheck "All", "Sloan", and "DR7"
   4. Click any of the submit buttons
   5. On the left in the "Preferences" box change "max" to unlimited, "HTML Table" to "FITS (ascii) table, and then click submit

## Final Outputs

The files needed for FindSurroundings.py and FindSurroundingsV2.py will be created in the current directory once all four codes have been run. They will be titled: YangDR7ModelToNSA.fits, YangDR7PetroToNSA.fits, Simard1ToNSA.fits, Simard2ToNSA.fits, Simard3ToNSA,fits. If the shortened NSA catalog is used when creating the matched catalogs all will end in "_uat.fits" instead of just ".fits". Note that all end in "ToNSA.fits" which makes copying and moving them easy.