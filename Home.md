A multiband compressor is a more flexible version of a regular compressor, where the highest peaks of an audio signal are reduced to “flatten” the level. Here, several compressors work simultaneously on different parts of the spectrum, giving the user more control over the frequencies which are effected and the relative amount of attenuation applied to each region. It can be used to remove feedback, or other undesirable audio artefacts, as well as being useful for preparing music or sound effects to maximise the output from a given system while avoiding distortion or uneven frequency response. There are multiple methods for implementing each stage of the compression process (identifying peaks, responding to them and compensating the level) as well as in separating the bands.

The design of a multiband compressor will always require a trade-off between flexibility and usability. As a proof of concept, I chose to set the number of bands to a fixed number of three (low, mid and high), and that the compression would be applied to the whole region of that band (so not giving the user a choice of the “Q” setting). The user can choose the two cutoff frequencies that separate the bands, and after researching commercially available plugins and experimentation, I gave these ranges of 10-500Hz for the low/mid cutoff and 501-2000Hz for the mid/high cutoff. The default values were set to 225Hz and 725Hz respectively, and the corresponding sliders set to be skewed with these values in the middle. Each of these bands then had their own compression settings of threshold, ratio, attack, release and makeup gain. Again, I set ranges on each of these parameters based on evaluating presets of other implementations (notably, the simple in-built compressor in the Garageband DAW).

The user is presented with the interface as shown in Figure 1, where they can set the cutoff frequencies that divide the bands with rotary sliders, and the individual parameters for the compression settings for each band. The plugin saves settings when the host application is closed, and recalls them when the project is reopened. A future iteration of the plugin would include recallable presets, both factory set and user definable.

<p align="center">
<b>Figure 1: User Interface</b>
</p>

<p align="center">
<img width="500" src="https://github.com/dave-foster/multi-channel-compressor/blob/master/Images/Figure1.png">
</p>

Once the user interface elements were connected to appropriate instance variables, the dynamic separation of the bands was performed using IIR filters. The Juce IIRFilter class was used to provide the filter, and the in-built functions of the IIRCoefficients class used to set the filter coefficients based on the currently set cutoff frequencies. Inspection of the code for these functions shows that the same formulae and implementation is used as in the Reiss/McPherson text. The updateFilter() function is run whenever one of the sliders is moved (as well as in the prepareToPlay() function), which allows the user to change the band sizes dynamically while the audio is playing. Two separate filters for the left and right channels to avoid audio artefacts associated with the incorrect previous values being passed between iterations of the filter.
In the processBlock() method, the sample buffer is first copied into three temporary buffers, so that the original values are not overwritten when filtering. The three buffers are then passed through the low, mid and high filters respectively, to isolate the frequency bands. This is done on the left and right channels separately, for the reasons described above. The three buffers are then passed to the applyCompression() function, which uses enum values to set the parameters to the appropriate variables to avoid triplicating the code.

The Reiss/McPherson code for compression is then used, which makes the signal mono before performing a level check on a per sample basis, before calculating a gain coefficient for each sample in the buffer using the input value and the user parameters. Some slight changes were needed to update the code to the most recent syntax, including using getWritePointer() and applyGain() instead of getSampleData().
The three compressed buffers are then added together and passed to the output.

Figure 2 shows the results of passing sine tones at 100, 500 and 2000Hz generated in Audacity (at above and below the threshold) through the plugin with the default settings, and with the three thresholds iteratively set to -24Hz and 0Hz to test the response of the three bands. The basic function of the plugin appears to be successful, as it can be observed how the amplitude of the signal is gradually reduced when the threshold is breached, and only when the tone is in the range of the activated compression band.

<p align="center">
<b>Figure 2: The effect applied to sine waves</b>
</p>

<p align="center">
<img width="1000" src="https://github.com/dave-foster/multi-channel-compressor/blob/master/Images/Figure2.png">
</p>

Figure 3 shows the spectrogram of a piece of music (an extract from “Sway” performed by Michael Buble) - first without the plugin applied, then with each of the 3 bands activated with extreme settings (i.e. maximum gain on one band, minimum on the other two). Again, the noticeable attenuation in the
signal strength in the frequency bands shows that the plugin is operating as desired.

<p align="center">
<b>Figure 3: The spectrogram of the effect applied to a musical extract</b>
</p>

<p align="center">
<img width="1000" src="https://github.com/dave-foster/multi-channel-compressor/blob/master/Images/Figure3.png">
</p>

The multiband dynamic range compressor is shown to be implemented in JUCE using a 2 stage process of identifying and separating the desired frequency bands, and application of compression to each band before recombining the signal. Further work to improve and develop the implementation would include presets, bypass option on each band, allowing the user to set the number of bands and Q value of each one, and an indicator of when and where the compression is being applied.

References: Reiss, J. and McPherson, A. (2015). Audio effects. Boca Raton, Fla. [u.a.]: CRC Press, Taylor & Francis Group.