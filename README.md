<p align="center">
  <img src="images/logo.png" alt="CMU SINAD" width="180">
</p>

<h1 align="center">CMU SINAD</h1>

<p align="center">
  <b>A receiver sensitivity tester for the radio bench.</b><br>
  It drives a Rohde &amp; Schwarz CMU200 over the serial port and reads SINAD back.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?logo=windows&logoColor=white" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/price-free%20%C2%B7%20donationware-2ea44f" alt="Free and donationware">
  <img src="https://img.shields.io/badge/version-1.0-8a8f98" alt="Version 1.0">
</p>

---

## What it does

Setting up a receiver by ear is guesswork. This program puts the CMU200 to work
and gives you a number.

- **CONNECT** finds the CMU200 on its USB serial port and talks to it.
- **TEST TONE** sends the tone the receiver needs.
- **AUTO TEST** runs the measurement for you.
- **STOP MEASUREMENT** stops it at any time.
- **SAVE REPORT** writes the result to a file you can keep, print or send to a
  customer.

---

## What it looks like

<p align="center">
  <img src="images/board.png" alt="The test screen" width="100%">
</p>

---

## What you need

- A **Rohde &amp; Schwarz CMU200**, on a USB serial port.
- On the CMU200, set `Setup → Remote` to **COM**.
- Windows 10 or 11, 64-bit.
- The CMU200 talks over its serial port, so the COM number must be the one the
  instrument shows. If CONNECT does nothing, that is the first thing to check.

---

## Download

Go to [Releases](../../releases/latest) and take **`CMU_SINAD_Setup_1.0.zip`**.

1. Unzip it.
2. Run the setup inside.
3. Start CMU SINAD, pick the port, press **CONNECT**.

**A note about the blue box.** Windows may say "Windows protected your PC",
because the setup is not signed with a paid certificate. Click **More info**, then
**Run anyway**.

---

## Free, and donationware

The program is free. No trial, no key, no countdown. If it earns its place on your
bench, you can send a little.

Venmo: [@Davew41](https://account.venmo.com/u/Davew41)

---

## Support

[dwhitepix.com](https://dwhitepix.com)

---

<p align="center">
  <b>BY W3VAD &amp; KC6MFX</b>
</p>
