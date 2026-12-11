# Linux Python ID OCR starter: Remote Exam Proctoring Identity Check

Verify test takers at the start of an online exam and during the session.

Use this template to explore remote exam proctoring identity check with the FaceOnLive SDK on Linux (Python ID OCR).

## Prerequisites

- Python 3
- Linux
- The FaceOnLive ID Card and Passport package

## Use case notes

Proctoring checks run at the start of an exam and at random points during it. Store each result with a timestamp and let reviewers see the match outcome rather than the full video.

## Files

```
exam-proctoring-linux-id-ocr/
├── README.md
├── .gitignore
├── app.py
├── requirements.txt
├── frontend/index.html
├── frontend/styles.css
└── frontend/app.js
```

## Why this starter

- Identity check before the exam starts
- Periodic liveness checks during the session
- Matching against the registered student photo
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux), written in Python
- Includes a browser capture page in `frontend/` and a backend in Python

## Setup

1. Download the SDK files from [ID-Card-Passport-Recognition-SDK-Linux releases](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [ID-Card-Passport-Recognition-SDK-Linux](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux).
4. Start the on-premise SDK service on port 8082, activate it with your license, then start this backend and open `frontend/index.html` in a browser.

Tip: Test with sample documents you have permission to use, never real customer IDs.

## Handling data safely

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Related SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

## Notes

Keep your license key out of commits. If you improve the glue code, a pull request is welcome.
