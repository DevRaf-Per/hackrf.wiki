## Software Tools
### GNU Radio
HackRF can be used with [GNU Radio](https://www.gnuradio.org/) via [gr-osmosdr](https://github.com/osmocom/gr-osmosdr)

### SDR#
[SDR#](https://airspy.com/download/) is a Windows tool for exploring the spectrum.

## Handling HackRF data
### Matlab
```
fid = open('samples.bin',  'r');
len = 1000; % 1000 samples
y = fread(fid, 2*len, 'int8');
y = y(1:2:end) + 1j*y(2:2:end);
fclose(fid)
```