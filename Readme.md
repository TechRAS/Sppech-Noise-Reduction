
# Speech Noise Reduction Using MATLAB

A MATLAB-based digital signal processing project that reduces high-frequency noise from a speech signal using a Butterworth bandpass filter. The project generates a noisy speech signal at a target SNR of 5 dB, filters the signal, compares the input and output Signal-to-Noise Ratios (SNRs), and visualizes the signals in both time and frequency domains.

## Project Overview

Speech signals can be affected by background noise, which reduces clarity and listening quality. This project demonstrates a basic speech noise reduction technique using MATLAB.

A clean speech recording is first mixed with randomly generated high-frequency noise. The noisy signal is then passed through a second-order Butterworth bandpass filter with cutoff frequencies of 80 Hz and 5000 Hz to reduce unwanted frequency components while retaining much of the speech information.

The system evaluates the filtering performance by calculating the SNR before and after filtering.

## Key Features

- Reads a clean speech recording from a WAV file.
- Converts stereo audio into mono when necessary.
- Adds random high-frequency noise at a target SNR of 5 dB.
- Applies a second-order Butterworth bandpass filter.
- Uses zero-phase filtering with `filtfilt()` to avoid phase distortion.
- Calculates input SNR, output SNR, and SNR improvement.
- Plots clean, noisy, and filtered signals in the time domain.
- Generates spectrograms for frequency-domain analysis.
- Plays the clean, noisy, and filtered audio for comparison.
- Saves the noisy audio and SNR results in WAV, MAT, and CSV formats.

## Technologies Used

- MATLAB
- Digital Signal Processing (DSP)
- Butterworth Bandpass Filter
- Audio Signal Processing
- Signal-to-Noise Ratio (SNR) Analysis
- Spectrogram Visualization

## Requirements

- MATLAB
- Signal Processing Toolbox for functions such as `butter()`, `filtfilt()`, `highpass()`, and `spectrogram()`
- A clean speech recording named `clean_audio.wav`

## Project Structure

```text
Speech-Noise-Reduction/
├── speech_noise_reduction.m
├── clean_audio.wav
├── noisy_audio.wav
├── snr_results.mat
└── snr_results.csv
```

- `speech_noise_reduction.m` — MATLAB implementation of the noise reduction system.
- `clean_audio.wav` — Original clean speech recording used as input.
- `noisy_audio.wav` — Speech signal after adding noise.
- `snr_results.mat` — MATLAB file containing the SNR results structure.
- `snr_results.csv` — CSV file containing input SNR, output SNR, and SNR improvement.

The output files are generated when the script runs successfully.

## Methodology

### 1. Audio Input

The clean speech signal is loaded using `audioread()`. If the recording has two channels, it is converted into mono by averaging the channels.

### 2. Noise Generation

Random Gaussian noise is generated and high-pass filtered above 6000 Hz to emphasize high-frequency noise. Its initial power is calculated using a target SNR of 5 dB.

### 3. Noise Addition

The generated noise is added to the clean speech signal to create a noisy audio signal. This signal is saved as `noisy_audio.wav`.

### 4. Butterworth Bandpass Filtering

A second-order Butterworth bandpass filter is designed with the following cutoff frequencies:

- Lower cutoff frequency: 80 Hz
- Upper cutoff frequency: 5000 Hz

The `filtfilt()` function applies the filter in forward and reverse directions, providing zero-phase filtering.

### 5. SNR Calculation

The input and output SNR values are calculated by comparing the noisy and filtered signals against the original clean speech signal.

The SNR is calculated as:

\[
SNR = 10\log_{10}\left(
\frac{\sum x^2[n]}{\sum e^2[n]}
\right)
\]

where:
- \(x[n]\) is the clean reference signal.
- \(e[n]\) is the difference between the processed signal and the clean reference signal.

The improvement is calculated as:

\[
\text{SNR Improvement} = SNR_{\text{out}} - SNR_{\text{in}}
\]

### 6. Visualization

The project generates two figures:

- **Time-domain plots:** Compare the clean, noisy, and filtered speech waveforms.
- **Spectrograms:** Compare the time-frequency characteristics of the three signals.

### 7. Audio Playback

The script plays the clean, noisy, and filtered recordings sequentially so that the effect of noise reduction can be evaluated by listening.

## Results

The project achieved an **SNR improvement of 5.16 dB** in the reported experiment.

| Performance Metric | Result |
|---|---:|
| Target SNR used for noise generation | 5 dB |
| SNR improvement achieved | **5.16 dB** |

The filter reduces unwanted high-frequency components and improves the measured SNR for the tested recording.

*Note: The exact input and output SNR values depend on the audio file and generated noise. The reported 5.16 dB improvement is the result of the experiment; it may vary between runs because the noise is randomly generated.*

## How to Run

1. Clone or download the project repository.
2. Place your clean speech recording in the project folder.
3. Name the input file `clean_audio.wav`.
4. Open `speech_noise_reduction.m` in MATLAB.
5. Run the script.
6. Observe the waveform plots, spectrograms, SNR results, and audio playback.
7. Check the generated WAV, MAT, and CSV files.

## Limitations

- The bandpass filter primarily removes frequency components outside the selected speech band.
- Noise that overlaps with the speech frequency range may remain.
- The method is not a speech-specific noise separation algorithm and may remove useful speech components along with noise.
- The measured SNR improvement depends on the recording, sampling frequency, and random noise realization.

## Future Improvements

- Compare Butterworth, Chebyshev, and other filter designs.
- Evaluate adaptive filtering and spectral subtraction.
- Test the algorithm with different types of real-world noise.
- Add objective speech quality metrics such as PESQ or STOI where suitable tools are available.
- Develop a MATLAB GUI for interactive audio processing.

## Conclusion

This project demonstrates a practical application of digital signal processing for speech noise reduction using MATLAB. By adding controlled high-frequency noise and applying a Butterworth bandpass filter, it evaluates the improvement in speech signal quality using SNR measurements, waveform plots, spectrograms, and audio playback.

The implemented system achieved a reported **5.16 dB improvement in SNR**, demonstrating the effectiveness of frequency-selective filtering for the tested signal.
