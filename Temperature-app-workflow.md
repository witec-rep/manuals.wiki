# Overview
Workflow on how the temperature app works (https://temperature-analysis-app.herokuapp.com/)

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

- The app finds the spectrum with the least integrate signal
- Use that spectrum as background
- Subtract the selected spectrum from all the remaining spectrum
- It is valid as long as the area is large enough, 1um x 1um is considered large enough.
- Some times this method may produce odd results due to malfunction on the collection, if this is the case you can select manually the background to use.
- The scanned area is only half of the story, make sure you have pixel with a reasonable size. 20x20 pixel over 1umx1um gives you a reasonable density of information.

# Intensity mapping

- The Stokes side of the spectrum is direct proportional to the power of the laser, which means it can be used to retrieve the laser power impinging on the particle on each x,y position.

- the integrated signal of the stokes range is stored along with the information of the x,y position of the particle to find the laser shape
- Knowing the total laser intensity used during the experiment (usually 3mW used), with a simple proportion between the total intensity counts of the integrated stokes signal and the stokes signal in each position the laser intensity in each position is reconstructed
- Keep in mind that the power you measure comes before the microscope objective. The real laser power on the sample is 90% of the measured power, accordingly with the datasheet of the objective we are using.

![heat map](https://user-images.githubusercontent.com/77004018/110822578-1cc90a80-8289-11eb-8cfd-0080867b1673.JPG)

# Binning

- Since the integration time is about 5 sec, the signal is not as good as it would be if you had used 50 sec of integration time. To overcome this issue the app bin the data.
- First step, decide how many spectrum you want to bin together and keep that number for all the spectrum in the dataset. A standard number could be 10.
- The app then simply add together all the spectrum with similar intensity, 10 by 10 (for 10 as bin number).
- Once the anti-stokes signal starts going into the noise range the spectrum become useless, this mean that for the subsequent analysis you can selected just the first few spectrum so obtained
- Each dataset is different and you have to decide case by case the number of bin and number of spectrum to keep after the binning
- In the example here the binned spectrum are represented by the pixels with same colour dot on top

![heat map](https://user-images.githubusercontent.com/77004018/110822578-1cc90a80-8289-11eb-8cfd-0080867b1673.JPG)

- In the following plow is how a set of the binned spectrum look like. In this dataset I have binned 10 spectrum and selected the 10 most intense spectrum

# Ratio

The ratio is than produces:
- A spectrum is selected as reference
- Usually the one with the least intensity, but it can be modified
- The ratio looks like the one presented here

![ratio](https://user-images.githubusercontent.com/77004018/110822584-1cc90a80-8289-11eb-9c49-48f33a149443.JPG)

# Fit

Once the ratio is done, is time to find the temperature. There are many way to fit the data, the app can apply 4 different equations.

- the temperature of the reference is assumed and the assumption is then verified later

![a](https://user-images.githubusercontent.com/77004018/110822572-1b97dd80-8289-11eb-95b1-48d40c4d7339.JPG)

![b](https://user-images.githubusercontent.com/77004018/110822574-1c307400-8289-11eb-86ac-a92448b31909.JPG)

![c](https://user-images.githubusercontent.com/77004018/110822576-1c307400-8289-11eb-9814-443a0b18b0c1.JPG)

![d](https://user-images.githubusercontent.com/77004018/110822577-1c307400-8289-11eb-9921-0e2be8134190.JPG)

# Temperature

- The fit produce the temperature related at each spectrum as result
- The app plots the temperature as function of the power
- The intercept must be at 295K which is the temperature of the lab, if it is not you can modify the reference temperature
- The slope of the relation between temperature and power is one of the key parameter for this experiment.

![slope](https://user-images.githubusercontent.com/77004018/110822586-1d61a100-8289-11eb-8832-8a1e5fd7afd2.JPG)

# Key Parameters

- Temperature slope
- Laser power used
- Intensity of the integrated stokes spectrum range
- Intensity of the integrated anti-stokes spectrum range
- Diameter of the antenna
- Material of the antenna