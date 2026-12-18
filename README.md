# WhoIsSpeaking AI — Speaker Recognition Learning Project

Public educational project exploring how AI systems can distinguish between consenting, enrolled speakers using voice embeddings.

## Purpose
Demonstrate the difference between speech recognition ("what was said?") and speaker recognition ("which enrolled speaker produced the audio?"). The project is intended for learning and responsible experimentation, not covert identification.

## Core workflow
1. A speaker knowingly provides voice samples.
2. Audio is processed into speaker embeddings.
3. Enrollment samples are combined into a speaker profile.
4. A new recording is compared with enrolled profiles using cosine similarity.
5. The system returns a candidate or an Unknown result based on a configurable threshold.
6. An application may select a separate context for each enrolled speaker.

## Features documented by the project
- Consent-based voice enrollment.
- Speaker embedding extraction using SpeechBrain / ECAPA-TDNN.
- Multiple enrolled speaker profiles.
- Cosine-similarity comparison and threshold-based rejection.
- FastAPI API and interactive documentation.
- Speaker-specific context and memory foundations.
- Temporary raw-audio handling.

## Technology
Python 3.11+, FastAPI, SpeechBrain ECAPA-TDNN, and the dependencies listed in `requirements.txt`.

## Repository map
- `app/speaker/` — enrollment, embedding, and identification.
- `app/speech/` — speech processing.
- `app/assistant/` — context and memory foundations.
- `app/api/` — API routes.
- `examples/` — example usage.
- `tests/` — test area.
- `docs/architecture.md` — architecture notes.

## Local setup
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```
Open `http://127.0.0.1:8000/docs` for the interactive API documentation.

## API routes documented
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Health |
| GET | `/api/speakers` | List enrolled speakers |
| POST | `/api/enroll` | Enroll voice samples |
| POST | `/api/identify` | Compare an audio sample |
| DELETE | `/api/speakers/{name}` | Delete a speaker |
| GET / POST / DELETE | `/api/memory/{speaker}` | Speaker memory operations |

Confirm current route implementation before relying on this table in a deployed environment.

## Important limitations
A similarity score is not proof of identity. Thresholds must be calibrated for the intended speakers, devices, environments, and attack conditions. This MVP is not a high-assurance authentication system and must not be used for consequential identity decisions without extensive validation.

## Privacy and responsible use
- Obtain informed consent before enrollment.
- Do not secretly identify or track people.
- Protect voice recordings and derived embeddings as sensitive biometric data.
- Minimize raw-audio retention.
- Provide deletion and Unknown-speaker handling.
- Follow applicable privacy and biometric-data laws.

## License
MIT License. See [LICENSE](./LICENSE).
