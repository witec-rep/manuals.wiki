# Overview

- Collecting data
- Background removal
- Intensity mapping
- Binning
- Ratio
- Fit
- Temperature evaluation
- Relevant parameters

# Starting Data

Witec data output shape

![matrix](https://user-images.githubusercontent.com/77004018/110822580-1cc90a80-8289-11eb-8c7e-9af4753c5ced.JPG)

Each spectrum should appears something like a single spectrum presented in the following plot

![spectrum](https://user-images.githubusercontent.com/77004018/110822588-1d61a100-8289-11eb-893f-de809732305f.JPG)

# Background Removal

- Find the spectrum with the least integrate signal
- Use that spectrum as background
- Subtract the selected spectrum as background from all the remaining spectrum
- You can do this if your scanned area is large enough, 1um x 1um is considered large enough. If you use a smaller area size than you need to collect the background separately.
- Some times this method may produce odd results due to malfunction on the collection, if this is the case you may need to select by yourself the background using one of the spectrum far from the centre of the laser beam.
- The scanned area is only half of the story, make sure you have pixel with a reasonable size. 20x20 pixel over 1umx1um gives you a reasonable density of information.

# Intensity mapping

- The Stokes side of the spectrum is direct proportional to the power of the laser, which means it can be used to retrieve the laser power impinging on the particle on each x,y position.

- If you store the integrated signal of the stokes range with the information of the x,y position of the particle you can
easily find the laser shape
- Since you have measured the total laser intensity during the experiment (usually 3.5mW used), with a simple proportion between the total intensity counts of the integrated stokes signal and the stokes signal in each position you can reconstruct the laser intensity in each position
- Keep in mind that the 3.5 mW you measured comes before the microscope objective. The real laser power on the sample is 90% of the measured power, accordingly with the datasheet of the objective we are using.

![heat map](https://user-images.githubusercontent.com/77004018/110822578-1cc90a80-8289-11eb-8cfd-0080867b1673.JPG)

# Binning

- Since the integration time is about 5 sec, the signal is not as good as it would be if you had used 50 sec of integration time. To overcome this issue we can bin the data.
- First step, decide how many spectrum you want to bin together and keep that number for all the spectrum in the dataset. A standard number could be 10.
- You simply add together all the spectrum with similar intensity, 10 by 10 (for 10 as bin number).
- In this way you end up with a much smaller number of spectrum 1/(num of bin)
- Once the anti-stokes signal starts going into the noise range the spectrum become useless, this mean that for the subsequent analysis you can selected just the first few spectrum so obtained
- Each dataset is different and you have to decide case by case the number of bin and number of spectrum to keep after the binning
- In the example here the binned spectrum are represented by the pixels with same colour dot on top

![heat map](https://user-images.githubusercontent.com/77004018/110822578-1cc90a80-8289-11eb-8cfd-0080867b1673.JPG)

- In the following plow is how a set of the binned spectrum look like. In this dataset I have binned 10 spectrum and selected the 10 most intense spectrum
- Consider to save the set of powers used to create each spectrum here, you will need it to couple the temperature with the laser power.

# Ratio

The ratio is than produces:
- Select a spectrum as reference
- Usually the one with the least intensity is a good solution
- Produce the ratio between each spectrum and the reference, as presented here

![ratio](https://user-images.githubusercontent.com/77004018/110822584-1cc90a80-8289-11eb-9c49-48f33a149443.JPG)

# Fit

Once the ratio is done, you are ready to find the temperature. There are many way to fit the data, you are encouraged to try different approaches.

- All the equation that can be used on the ratio data consider 2 temperatures. You can use the relation between temperature and power 𝑇1 = 𝐶𝑃1 + 𝑇0 to reduce the equation to a single temperature, or assume the temperature of the reference and check on the results if it was a good assumption.
- The equation (A) is the most standard, you can start with that. The data you have at this point can be fit with it.


![a](https://user-images.githubusercontent.com/77004018/110822572-1b97dd80-8289-11eb-95b1-48d40c4d7339.JPG)

![b](https://user-images.githubusercontent.com/77004018/110822574-1c307400-8289-11eb-86ac-a92448b31909.JPG)

![c](https://user-images.githubusercontent.com/77004018/110822576-1c307400-8289-11eb-9814-443a0b18b0c1.JPG)

![d](https://user-images.githubusercontent.com/77004018/110822577-1c307400-8289-11eb-9921-0e2be8134190.JPG)

# Temperature

- The fit should produce the temperature related at each spectrum as result which wasn’t the reference
- You should be able to back track the range of powers for each spectrum and therefore for each temperature
- If you plot the temperature as function of the power you should end up with something similar to the plot here.
- The intercept must be at 295K which is the temperature of the lab
- The slope of the relation between temperature and power is one of the key parameter for this experiment.

![slope](https://user-images.githubusercontent.com/77004018/110822586-1d61a100-8289-11eb-8832-8a1e5fd7afd2.JPG)

# Final Parameters

- Temperature slope
- Laser power used
- Intensity of the integrated stokes spectrum range
- Intensity of the integrated anti-stokes spectrum range
- Diameter of the antenna
- Material of the antenna