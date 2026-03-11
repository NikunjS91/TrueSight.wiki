# State Diagram

> Lifecycle of an image through the TrueSight registration and analysis pipeline.

**← [Back to System Architecture](Home#system-architecture)**

---

```mermaid
stateDiagram-v2
    [*] --> Uploaded : User uploads image

    Uploaded --> Registering : POST /register
    Registering --> Registered : pHash + CLIP stored
    Registering --> RegistrationFailed : Invalid file or error

    Uploaded --> Analyzing : POST /analyze
    Registered --> Analyzing : POST /analyze (known image)

    Analyzing --> Authentic : Trust score > 85
    Analyzing --> Suspicious : Trust score 70-85
    Analyzing --> Manipulated : Trust score < 70
    Analyzing --> Unregistered : No match found
    Analyzing --> AnalysisFailed : Error or timeout

    Authentic --> [*]
    Suspicious --> [*]
    Manipulated --> [*]
    Unregistered --> [*]
    RegistrationFailed --> [*]
    AnalysisFailed --> [*]
```

---

## State Descriptions

| State | Description |
|-------|-------------|
| **Uploaded** | Image received by the system; not yet processed |
| **Registering** | pHash and CLIP embedding being computed; SQLite write in progress |
| **Registered** | Image fingerprints stored; image is now part of the known dataset |
| **RegistrationFailed** | File was invalid (non-image, corrupt, too large) or a server error occurred |
| **Analyzing** | Comparing submitted image against all registered fingerprints |
| **Authentic** | Trust score > 85 — high confidence the image matches a registered original |
| **Suspicious** | Trust score 70–85 — partial match; possible minor edit or compression artefact |
| **Manipulated** | Trust score < 70 — significant deviation from any registered image |
| **Unregistered** | No sufficiently close match found in the registration database |
| **AnalysisFailed** | Error during pHash computation, CLIP inference, or database query |

---

## Trust Score Thresholds

| Range | Verdict | Meaning |
|-------|---------|---------|
| > 85 | ✅ Authentic | Very high match probability |
| 70 – 85 | ⚠️ Suspicious | Possible manipulation or heavy compression |
| < 70 | ❌ Manipulated | Strong evidence of alteration or AI generation |
| No match | 🔍 Unregistered | Source image not in the provenance database |

---

## Navigation

- [← Home](Home)
- [Context Diagram](Context-Diagram)
- [ER Diagram](ER-Diagram)
- [Sequence Diagram](Sequence-Diagram)
- [Class Diagram](Class-Diagram)
