# Set-up

![setup](https://user-images.githubusercontent.com/77004018/110819660-4df40b80-8286-11eb-8c02-ff06936a0bb9.JPG)

![setup2](https://user-images.githubusercontent.com/77004018/110819664-4e8ca200-8286-11eb-9735-9fd227f5678d.JPG)

# Description

![descrizione](https://user-images.githubusercontent.com/77004018/110819939-90b5e380-8286-11eb-9458-635d4138c5eb.png)

The Pump is focused on the sample and the heat produced by the absorption of the light from the sample is propagated into the substrate with mechanical oscillations.
The probe laser is deflected by those oscillation, and the fluctuation on the probe are detected on a photodiode.
The probe laser after having hit the substrate is focused on a single mode fiber which leads the laser to the photodiode. Since the coupling with the fiber is highly sensitive to the position of the laser, the fluctuation on the laser are measured as fluctuation in the signal out of the photodiode.
If the pump has a repetition rate, this modulation can be read on the photodiode. The intensity of this signal is directly related to the absorption
spectrum of the sample.

# Sample

At the time of writing this handbook only samples with uniform films of TiN and Au have been successfully tested. TiN and Au nanoparticles have been
tried as well but without success. In all the sample I have been working on the thickness of the coating was in a range from 30 to 50 nm.

# Overview

- The grey line represents the pump laser
- The red line represents the probe laser
- The yellow line represents the white lamp for imaging

- HeNe laser is used as probe
- Any laser with a power above 200uW and the capability of tuning the wavelength and modulating the output with a frequency from 10kHz to 150kHz can work as pump
- The photodiode is linked to an oscilloscope which perfume the FFT on the fly and the data is then saved on a computer
- Alternatively the photodiode can be plugged into a lock-in amplifier with the modulation given to the pump as seed

# Experiment

- Turn on the probe and the lamp
- Switch the ND filters in front of the probe

![nd1](https://user-images.githubusercontent.com/77004018/110820309-e1c5d780-8286-11eb-8fb8-0c95fc412c80.JPG)

- Switch the lamp mirror in front of the lamp

![lamp1](https://user-images.githubusercontent.com/77004018/110820304-e12d4100-8286-11eb-84d3-11a5d18b5edf.JPG)

- Switch the mirror in front of the camera

![camera1](https://user-images.githubusercontent.com/77004018/110820296-e094aa80-8286-11eb-8ffa-555a0770bf5b.JPG)

- Connetct the camera to the PC and read the image with the torlab software
- Focus the probe on the sample with the xyz stage

![sample1](https://user-images.githubusercontent.com/77004018/110820287-df637d80-8286-11eb-9bcd-7c45271884e1.JPG)

- Once you are happy with the focus turn on the pump
- Remove the mirror in front of the lamp

![lamp2](https://user-images.githubusercontent.com/77004018/110820305-e12d4100-8286-11eb-9ce5-7ae91b8a4f63.JPG)

- Adjusting the angle of the mirror presented here below, bring the pump spot right on top of the probe spot

![lamp3](https://user-images.githubusercontent.com/77004018/110820308-e12d4100-8286-11eb-8b5f-280d8ff1b24e.JPG)

- Remove the mirror in front of the camera

![camera2](https://user-images.githubusercontent.com/77004018/110820300-e094aa80-8286-11eb-97af-0b06b1a04301.JPG)

- remove the ND filter from the probe line

![ND2](https://user-images.githubusercontent.com/77004018/110820311-e1c5d780-8286-11eb-9b81-0152f4c54778.JPG)

- Keep the bandpass filter on the laser path

![band1](https://user-images.githubusercontent.com/77004018/110820291-dffc1400-8286-11eb-83e5-1661b33440e7.png)

- Turn on the photodiode
- Turn on the oscilloscope and set in into DC mode
- Using the xyz stage on the fiber maximize the signal on the oscilloscope

![fiber](https://user-images.githubusercontent.com/77004018/110820302-e094aa80-8286-11eb-97af-f1e10877cc1e.JPG)

- When the signal is at the maximum switch the oscilloscope to AC mode
- Remove the bandpass filter

![band2](https://user-images.githubusercontent.com/77004018/110820292-dffc1400-8286-11eb-8882-5901b92d7678.JPG)

- Verify if the probe modulation is visible on the oscilloscope, if it is not, improve the alignment
- Switch the bandpass filter on the laser path

![band3](https://user-images.githubusercontent.com/77004018/110820293-dffc1400-8286-11eb-8623-98cee6a1fb35.JPG)

- Start collecting with the chosen method
- If you are using the oscilloscope as FFT generator you can use the Keysight software. It allows to record data from the oscilloscope with simple
routine. You can save up to hundreds of spectrum to average the noise out

![app`](https://user-images.githubusercontent.com/77004018/110820290-df637d80-8286-11eb-942c-a89eb3da9cd6.JPG)

- If you are using the lock-in amplifier, you can read the lock-in signal with the oscilloscope and use the Keysight software to save the data as well

# Results

- If you are using the oscilloscope you should collect something like the one here below. At the pump repetition rate you should have the first peak and
then the higher armonics with regular pitch

![plot](https://user-images.githubusercontent.com/77004018/110820312-e1c5d780-8286-11eb-8482-abe230d1abd3.JPG)

- If you are using the lockin-amplifier you should read a constant signal out which represent the intensity of the first peak in the time domain. If you
collect multiple time frame and you stitch them together you can obtain something like the plot here below

![plot2](https://user-images.githubusercontent.com/77004018/110820313-e1c5d780-8286-11eb-8212-f681dd525c1d.JPG)

- The goal here if to measure the intensity of the first armonic at different pump wavelength, in order to reconstruct the absorption spectrum

