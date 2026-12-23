# E&C QR Attendance scanner

A phone web app that reads student QR cards with the live camera and sends each scan,
with the phone's GPS position, to the department's Google Apps Script web app.

This repository holds no secret key, no student list and no photos.
The web app link with its key is pasted once on each phone and stays in that phone's browser only.

QR reading uses jsQR (Apache License 2.0, see jsQR-LICENSE.txt) when the phone has no built-in QR reader.
