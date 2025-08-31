Welcome to the Python_AudioLogger wiki!

# About:
Logs USB microphone audio input stream and allows calibration to 94dB. Detects dBA noise peaks. A-Weighting filter used from ([https://github.com/endolith/waveform-analysis](https://github.com/endolith/waveform-analysis)). Logs noise events in local wave files upon occurrence. Timestpam in filename as well as dbA Peak value.

## Devices used to develop this application:

### Behringer&trade; USB Audio Interface 
<p align="center">
  <img src="https://github.com/MirkoThulke/Python_AudioLogger/blob/master/_pictures/DSC_0485.JPG"
       width="600" />
</p>

> UMC U-Phoria&trade; UMC204HD, sampling frequency = 48000Hz.
> Other USB interfaces are on the market with similar specs.

### Behringer&trade; ECM8000 measurement microphone and microphone stand with mechanical decoupling
<p align="center">
  <img src="https://github.com/MirkoThulke/Python_AudioLogger/blob/master/_pictures/DSC_0486.JPG"
       width="400" />
</p>

> The microphone has a linear transfer function 
> It is a condenser microphone and needs 48 Phantom power which is provided by the USB audio interface.
> It is extremely affordable


### Microphone calibration device
<p align="center">
  <img src="https://github.com/MirkoThulke/Python_AudioLogger/blob/master/_pictures/DSC_0490.JPG"
       width="400" />
</p>
> The calibrator  produces 94dB at 1000Hz. 

<p align="center">
  <img src="https://github.com/MirkoThulke/Python_AudioLogger/blob/master/_pictures/DSC_0495.JPG"
       width="400" />
</p>

> The calibrator  produces 94dB at 1000Hz. 
> Using the calibrator, you are able to rely on the dbA values that you measure. You can by a calibrator for a non-professional use case via Chinese online sellers for about 100€. Which is within an acceptable price range for hobby purpose.


### Software development process
> The python Code is tested by unit, integration and smoke test cases
> The local python setup (packages, pip version)
> The testcases can be run with a local Jenkins pipeline script (_jenkins.txt_), which is provided
> installed python packages are archieved in the _requirement.txt_ file.

***
<p align="center">
  <img src="https://github.com/MirkoThulke/Python_AudioLogger/blob/master/_pictures/Jenkins on AWS – 2025  (V01) – 1.png"
       width="1000" />
</p>

<p align="center">
  <img src="https://github.com/MirkoThulke/Python_AudioLogger/blob/master/_pictures/Jenkins on AWS – 2025  (V01) – 2.png"
       width="1000" />
</p>

***
![image](https://github.com/user-attachments/assets/24799e34-9884-44f0-9234-2311513b6d11)
![image](https://github.com/user-attachments/assets/cf50aea3-dfc0-440e-85b6-2cf7c4832ddf)
***
