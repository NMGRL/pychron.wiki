# Calibrating detectors with Pychron
Use the ICFactor pipeline to calculate ICFactors for your detectors. An ICFactor is a multiplier applied to the isotope intensity. The simplest approach is to make all detectors relative to one reference detector.  The reference detector (e.g. H1) will always have an ICFactor of 1.  To calculate the ICFactor for your CDD measure an airshot of known 40/36 composition (e.g. 295.5) by multicollectiong 40 on H1 and 36 on CDD.  Setup you ICFactor pipeline with Numerator=H1, denominator=CDD and standard ratio=295.5 

For calibrating detectors using a peak hop the procedure is similar.  Measure Ar40 on all detectors. setup your ICfactor pipeline with Numerator=H1, denominator=AX, standard ratio =1


Below is an example of setting an ICFactor for AX using an airshot with a known 40/39 ratio. 
![image](https://user-images.githubusercontent.com/2035568/102420189-c9635b00-3fbe-11eb-87f5-3fc593a67220.png)