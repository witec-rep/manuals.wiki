## Cleaning

1. Sink the substrate into a solution DECON/Water 1:100 for a long period, ideally 24 hours,
but any time longer than 30 min will do.
2. Rinse with water, and without drying the substrate sink it into acetone
3. Sonicate the sample for 5 min, 100% power, 38 kHz
4. Sonicate the sample for 5 min, 100% power, 80 kHz (in this order)
5. Rinse the sample with IPA and dry with nitrogen
6. Plasma ash the sample with 100% power, 5 min

**Note:** if your substrate is delicate, or if you already have a material deposited on top of it do not use DECON and sonication, sink the sample in acetone for 10 min instead. Then perform 5 and 6.

## Spin Coating

1. If the cleaning has not been performed immediately before the spin coating, a 30 sec of
plasma ash is required (plasma turn the surface iodophilic improving the flatness of the resist)
2. Place the sample on the spin coater and drop PMMA 475, spin with 3500 rpm, 3500
acceleration, 1 min
3. Bake the sample 180 C, 5 min
4. Remove the sample from the hotplate, lie the sample on a cold surface for 10 sec, then put it back into the spin coater
5. Drop PMMA 950, spin with 3500 rpm, 3500 acceleration, 1 min
6. Bake the sample 180 C, 5 min
7. Remove the sample from the hotplate, lie the sample on a cold surface for 10 sec, then put it back into the spin coater
8. Drop E-spacer, spin with 2000 rpm, 2000 acceleration, 1 min
9. Bake the sample 90 C, 1min
10. Remove the sample from the hotplate, lie the sample on a cold surface for 10 sec

**Note:** The 2 PMMA layer are used to improve the lithography quality, if you do not need 2 layer,
remove step 2, 3, and 4, and use PMMA 950 directly instead.

**Note2:** PMMA 475 is more sensitive than 950, this means that during the developing process it
will produce and undercut, ideal from the deposition and lift off.

![Picture1](https://user-images.githubusercontent.com/77004018/110790219-b0d6aa00-8268-11eb-8123-906af8d3f6e2.png)

**Note3:** If your substrate is already conductive, you can remove step 7, 8, 9 and 10.

## EBL

1. The EBL process is based on you design. If you are performing a 2 step lithography remember
to put markers and split your design into at least 2 layers.
2. For High resolution lithography I would suggest 30kV, 10um aperture, 450 uC/cm^2
3. For standard resolution or 2 step lithography I would suggest 20kV, 10um aperture, 450 uC/cm^2
4. For imaging 10kV, 30um aperture
5. To help you on generating the design you need, you can use the web application https://webpattern-generator.herokuapp.com/ the handbook is save on the nanofab sharepoint

## Developing

1. After the EBL exposition, sink the sample into water for 1min, to remove the e-spacer layer.
2. Dry the sample with nitrogen
3. Sink the sample into the developer (MIB/IPA 1:3) for 20 sec
4. Rinse the sample into IPA for 30 sec
5. Dry with nitrogen
6. Plasma ash the sample with 50% power, 20 sec

**Note:** if the sample doesn’t have a E-spacer layer avoid step 1 and 2

**Note2:** the developing times are based on the dose I suggested, if you use a different dose during the lithography be aware that you may need a different developing time

## Deposition

1. Load the sample into the evaporator
2. Deposit the needed material
3. Unload the sample

**Note:** if you have used the 2 PMMA layers, there is no need for an adhesion layer

**Note2:** The deposition must be a thermal evaporation, sputter coating will prevent you to
perform a lift-off afterwards

**Note3:** if possible use the central crucible

**Note4:** if you are producing a RIE hard mask, I suggest Cr, but Au or Al can work as well.

![Capture](https://user-images.githubusercontent.com/77004018/110799899-8fc78680-8273-11eb-9e73-b753532d5f08.PNG)

## Lift-off

1. Sink the sample into acetone and leave it there for 24 hours
2. Take a syringe and spray acetone onto the sample to remove the floating layer of material
3. Repeat until all the material but the patter are left on the sample
4. Rinse the sample with IPA and Dry with nitrogen

**Note:** if you were producing a direct structure your process end here, if this was a mask for a dry etching than you have produced your mask

**Note2:** if you are working with tricky structures such as donut-like, the central spot could not be removed during the lift-off due to collapsed PMMA or similar. In these situation there are few things you can try:
- use a single layer and place an adhision layer before the deposition of your main material
- either way (2 PMMA layer or 1 PMMA layer) when you put the sample in acetone for the lift off process, you can sonicate it with a low power (30 to 50%) for a short time (5 sec) to 38kHz and 80kHz with this order.

![Capture2](https://user-images.githubusercontent.com/77004018/110800393-082e4780-8274-11eb-8329-0febf1acb762.PNG)

## RIE

1. The RIE process and recipe depends on the material you need to etch, on the mask you have
selected and on the gasses available on your RIE
2. In most cases a Cr mask works just fine
3. The thickness of the mask depends on the thickness you need to etch, a Cr mask of 30nm
with a process that uses Cl gasses can withstand for 1 min of etching, on average

![Capture3](https://user-images.githubusercontent.com/77004018/110800606-4461a800-8274-11eb-85b2-abe63f434606.PNG)

## Wet etch

1. This step depends on the material you have used as hard mask
2. Sink the sample into the etchant to remove the mask, if it was a Cr mask use Cr etchant (1
min is sufficient to fully remove 30nm of Cr)
3. Rinse the sample, if you have used Cr, rinse into water for 30 sec and then into new water for 30 additional sec
4. Dry with nitrogen

**Note:** if you have been using a soft mask as a resit, the process is still identical, you may need to use acetone or KOH or piranha solution to remove it

**Note2:** if you have been using Au as mask, use the Au etchant

**Note3:** if you have been using Al as mask, use the KOH as etchant

![Capture4](https://user-images.githubusercontent.com/77004018/110800831-8559bc80-8274-11eb-8e60-b1731bd2ef52.PNG)

# EBL 2 step Lithography

1. The sample preparation is exactly the same described here above
2. The EBL process on the first step is the same as well, with the note that you write only half of the structure you are interested in. The Energy used should be 20 kV with 10 um aperture.

![Capture5](https://user-images.githubusercontent.com/77004018/110801336-0d3fc680-8275-11eb-9077-f0f0c698ebc8.PNG)

3. The developing, evaporation and the lift-off are the same as above
4. The sample after the first lift-off has half of the structures
5. The sample is plasma ash for 1 min at 100% of power
6. The sample is spin coated with the same process used initially
7. The EBL is now performed finding the markers placed on the first run. The energy used is 20 kV with 10 um aperture, and the detector has to be the secondary electron detector. A 3 point alignment is mandatory. And an automatic alignment on the markers on the fly is mandatory as well. The layer selected now should be only the one with the other half of the sample.

![Capture6](https://user-images.githubusercontent.com/77004018/110801527-411aec00-8275-11eb-9610-c92d97159bd9.PNG)

8. Developing, evaporation and lift-off are identical to the first run

# RIE etching

1. The RIE recipe depends on the material you need to remove, on the mask you have and on
the gasses you can use.
2. A standard recipe to remove TiN with a Cr mask would use Cl2:BCl2:Ar (84/18/18 sccm)

**Note:** the numbers used here are referred to the RIE located in the LCN clean room, if you are using a different instrument those numbers could work differently for you.

**Note2:** The recipe used on the LCN is called Yi_TiN, if the recipe on the RIE mentions different numbers use the ones present on the RIE, and check on the logbook for the etching rate.