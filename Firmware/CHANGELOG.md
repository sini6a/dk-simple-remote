# Changelog

## 0.6.12-no2m

- Accept only the LE 1M and LE Coded PHYs (GAPROLE_PHY_TX/RX_SUPPORTED); the
  host can no longer switch the link to 2M, which has the shortest range.
  Advertising and connection setup stay on 1M; no PHY change is requested.

## 0.6.11-tx6-xtal12

- Set the CH583 internal 32MHz crystal load capacitance to 12pF at boot, matching
  the fitted 12pF crystal (C6/C7 not fitted). Previously the chip's reset
  value was used: 16pF (R8_XT32M_TUNE = 0x32, datasheet V1.9 §6.3), which
  pulls a 12pF crystal slow and the RF carrier off frequency.
- Add APP_XT32M_LOAD_PF (even values 10-24pF).
- Raise BLE transmit power from -5dBm to +6dBm, the CH583 maximum (-5dBm
  needed the remote very close to the Android TV). +1 to +6dBm are now
  selectable with APP_TX_POWER_DBM.

## 0.6.10-latency30

- Request connection latency 30 instead of 4: about one wake per 0.93s instead
  of every 150ms while connected and idle. Key presses are not delayed.
- Add APP_CONN_TIMEOUT (5s) with a build-time check against Apple's accessory
  connection-parameter limits.

## 0.6.9-battery-cal

- Add APP_BATTERY_CAL_SCALE, a per-board gain correction for the internal
  battery measurement. Set to 1.0586 for the reference board (meter 2979mV,
  reported 2814mV).

## 0.6.8-battery

- Measure the battery every 12 hours instead of every 30 minutes, resuming the
  schedule across reconnects.
- Start connected measurements 10s after connecting and keep the best of three
  readings 2s apart, rejecting radio-burst voltage dips.
- Change the reported level only after two consecutive measurements agree.

## 0.6.2-low-tx

- Configure BLE transmit power at -5dBm throughout the SDK/application build.
- Add live/boot DC/DC and analog/peripheral diagnostic readback.
- Preserve the previous connection/sleep behavior. RF range/current validation pending.

## 0.6.1-curve

- Replace guessed battery percentages with a traceable Energizer curve estimate.
- Advertise Battery Service and attempt one service-cache refresh per boot.
- Battery reporting confirmed working on hardware.

## 0.6.0-battery

- Add real internal voltage measurement, cached Battery Service and sparse sampling.
- Gate unused peripherals and request idle connection latency four.

## 0.5.0-gpio-sleep

- Add GPIO wake, event-driven input sampling, BLE sleep and crystal settling.
- Bound advertising and remove the normal periodic diagnostic heartbeat.

## 0.4.0-wch-base

- Restore official WCH pairing/reconnect procedures and working Android TV controls.
