# A2E-TRI firmware change log

Newest version first. An update includes all changes from the versions before it, so you can go directly
to the newest one. Read **Action required** for every version you skip.

## V1048 - 2026-12-29

We recommend this update for all sensors, especially if you use single-axis mode or stream data over TCP.

### Action required

- **Check results recorded in single-axis mode** (`AXIS_X`, `AXIS_Y` or `AXIS_Z`) with V1037. The reported sample
  rate, and all frequencies calculated from it, were three times too high. See the known issue under V1037.
- **Remove any correction for this** from your own software. The reported rate is now correct.
- If your software uses `Command.stream_fft` to turn the FFT stream on or off permanently, use
  `set_network_config` with `fft_stream` instead.
- **Check `ntp_min_ms_error_to_update`** if you have set it. It was applied in microseconds by mistake and is now
  applied in milliseconds. With a value of 50, the clock is now only corrected when it is more than 50 ms off. We
  recommend 0, the default, which corrects the clock at every synchronisation.

### Changed

- **Starting and stopping a stream no longer changes the saved settings.** `Command.stream_data` and
  `Command.stream_fft` now apply until the next restart. The saved `data_stream` and `fft_stream` settings
  decide what the sensor sends after power-on.
- `debug_str` in the sensor information now contains connection counters. Please include this text if you
  contact us about a connection problem.

### Fixed

- **Wrong sample rate in single-axis mode.** The sensor sent only a third of the samples but reported the full
  rate. It now sends the full rate.
- **Late timestamps in single-axis mode**, by about 19 ms to 0.6 s depending on `odr_div`.
- **Gaps of about 2 seconds when streaming over TCP.** We saw them with raw and FFT data together in
  single-axis mode. With V1048, the same test ran for 75 minutes without a gap.
- **Data marked as not synchronised although it was.** After about 66 minutes with the default settings, the sensor
  set `FLAG_NO_TIME_SYNC` on all data, even though its clock was still being synchronised.
- `Command.stream_data` had no effect.
- The FFT stream over UDP stopped when the TCP connection for raw data was down.
- The sensor did not always reconnect after the receiver closed the TCP connection.
- If the receiver disappeared without closing the connection, the sensor could take over 2 hours to notice.
  It now takes about 25 seconds.
- In rare cases, streaming over TCP could stop until the sensor was restarted.
- `FFTStream.duration_ns` was always 0.
- The sensor could report the wrong bootloader version. It now reports 0 if the version is unknown.

### Improved

- **Safer storage of settings.** Settings and calibration are now stored as two checked copies, so a power
  loss while saving does not reset the sensor. Existing settings are converted automatically.

## V1037 - 2026-08-17

Replaces V1036, which sensors could not install. It includes all changes since V102F.

### Action required

- **Calibrate again** if the sensor was calibrated with `odr_div` above 1. The stored offsets are too small.
- **Remove your own FFT scale factors.** FFT values are now correct, so the numbers change.
- **Expect earlier timestamps**, by up to about 77 ms depending on the FFT size. This is a correction.

### Added

- **DC and gravity removal** (`dc_removal`), off by default. Cutoff: 0.1, 0.5, 1, 2, 5 or 10 Hz.
- **Time sync mode** (`ntp_mode`): ask a server, listen for broadcast time, or off.

### Changed

- **FFT amplitudes are correct** at every FFT size and in both number formats.
- The FFT is always calculated in floating point. The Q15 or Float32 setting only changes how it is sent.
  Q15 has about 18 dB more dynamic range.
- **Timestamps mark the first sample** of each data block and FFT window. They used to mark the last one.

### Fixed

- **The remote restart command did not restart the sensor.**
- Time sync from broadcast messages did not work.
- Turning on the FFT stream while the sensor was running sent no data until another setting was changed.
- Calibration offsets were too small with `odr_div` above 1.
- With FFT size 256, some FFT frames were sent twice, and the first frame had a wrong sample rate.
- The reported FFT frame rate was half the real value.
- The sensor now restarts after a factory reset.

### Known issue

- **Wrong sample rate in single-axis mode** (`AXIS_X`, `AXIS_Y` or `AXIS_Z`), in V1037. The reported
  sample rate is three times too high, so frequencies calculated from it are also three times too high.
  Divide them by three. Vibration above the real, lower frequency range can also appear at a wrong
  frequency, and this cannot be corrected afterwards. Two-axis, three-axis and vector modes are
  not affected. **Fixed in V1048.**
- **Data can be marked as not synchronised although it is.** `FLAG_NO_TIME_SYNC` is set on all data once the sensor has
  been running for longer than `ntp_interval_s` plus 10 %. The timestamps may still be correct. **Fixed in V1048.**

## V102F - 2026-07-07

### Added

- **Streaming over UDP** as an alternative to TCP, set separately for raw data and FFT.
- **Operation without a DHCP server.** The sensor uses a 169.254.x.x address, and streaming works over TCP and
  UDP.

### Fixed

- Large FFT frames are sent more reliably over UDP under high load.
