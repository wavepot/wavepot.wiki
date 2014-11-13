# Wavepot Javascript Environment

## Predefined Variables

 * `sampleRate` - the sampling frequency. How many times dsp() is called per second.

## Recognised Functions

Functions that are recognized by the environment if they appear in the program.

### dsp

    export function dsp(time) {
        return sample;
    }

Input:

 * time   - Current time in seconds, guaranteed to be increasing since the last call.

Output:

 * sample - The sample returned by the function, a value between -1.0 and +1.0