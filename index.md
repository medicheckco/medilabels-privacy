---
title: Privacy Policy - Medicheck Labels
---

# Privacy Policy: Medicheck Labels

*Effective date: 17 December 2026*

Medicheck Labels ("the app") is an Android app that pharmacies use to create and print medicine dispensing labels. It is published by Medicheckco ("we", "us").

**In short: the app works entirely on your device. We do not collect, receive, store, sell or share any personal data. The app has no accounts, no advertising, no analytics and no tracking.**

## 1. What the app stores, and where

Everything you enter stays in the app's private storage on your device:

- **Pharmacy details:** pharmacy name, phone number and label footer text.
- **Medicine list:** names, generic names, strengths, dosage forms and the other medicine details you enter or import.
- **Label templates, printers, instruction phrases, translations and presets** that you set up.
- **Dispensing sessions and labels.** A label can include optional patient details (patient name, patient reference number, prescription reference number, prescriber and pharmacist). All patient fields are optional.

We never receive any of this data. No copy is sent to us or to anyone else.

**Privacy mode (on by default).** While privacy mode is on, the patient name and patient reference are printed on the label but are not kept in the app's records after the session.

**Automatic deletion.** Finished dispensing sessions, together with their labels and print history, are deleted automatically on the device after the period you choose in Settings (90 days by default; 7 days, 30 days, 1 year or "until I delete them" can also be chosen). You can also delete all finished sessions at any time. Medicines, templates, printers, translations and settings are kept until you change or delete them.

**Encryption.** The app's database is protected by Android's own device encryption. The app does not add a separate layer of encryption to it. Backups made from the app are encrypted (see section 4).

## 2. Permissions the app uses

| Permission | Why | When it is asked |
|---|---|---|
| Camera | To scan a medicine barcode. Images are decoded on the device and discarded straight away; no image is stored or sent. Scanning is optional: codes can always be typed. | Only when you tap Scan. |
| Nearby devices (Bluetooth connect) | To send labels to a Bluetooth label printer you have already paired. The app does not scan for devices and does not use your location. | Only when you set up or use a Bluetooth printer. |
| Internet | Only to send label data straight to a network printer at the address you type in. The app makes no other network connection. | Not asked; granted at install. |
| USB (no permission declared) | To send labels to a USB printer. Android asks you to allow each USB device. | When you connect a USB printer. |
| Biometrics / device lock | Optional app lock. Unlocking uses your device's own fingerprint, face, PIN, pattern or password. The app never sees, stores or sends them. | Only if you turn on app lock. |
| Background work, wake lock, start at boot, network state | Used by Android's WorkManager library to run the daily automatic deletion described in section 1. The deletion runs on the device and uses no network. | Not asked; granted at install. |

## 3. Data sent off the device

The app sends data off the device only in these cases, each started by you:

- **Printing:** label images go only to the printer you chose, over Bluetooth, USB or your local network.
- **Exporting a label** (PNG or PDF), **exporting a translation review sheet** or **making a backup:** the file is saved only where you pick it in Android's file picker. If you pick a cloud folder there, that service's own privacy policy applies to the file. Exported labels and backups can contain patient details you entered; keep them safe.

The app contains no advertising, analytics, crash reporting or tracking software. A check in the app's build process stops the build if well-known advertising or analytics components (such as Firebase or Google advertising) are found.

## 4. Backups

- **Android cloud backup is switched off** for the app's database, so patient data is never copied to a cloud backup automatically.
- **The app's own backup** creates one file, encrypted with AES-256 using a passphrase you choose. The passphrase is never stored, and we cannot recover it. The file is saved only where you choose.

## 5. Your control

You can view, change or delete everything the app stores from inside the app. Uninstalling the app deletes all of its data from the device. Because we hold no data about you, there is nothing for us to access, correct or delete on our side.

## 6. Responsibility for patient data

The pharmacy using the app decides what patient details to enter and is responsible for handling them under the laws that apply to it (for example, health-data and data-protection law). Medicheck Labels helps by keeping data on the device, making patient fields optional, turning privacy mode on by default and deleting old sessions automatically.

## 7. Children

The app is a professional tool for pharmacies. It is not directed at children and does not knowingly collect data from children.

## 8. Changes to this policy

If the app's handling of data changes, we will update this policy and its effective date, and describe the change in the app's release notes.

## 9. Contact

Questions about this policy: **medistock.us@gmail.com**
