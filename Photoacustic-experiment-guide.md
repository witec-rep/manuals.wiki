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
