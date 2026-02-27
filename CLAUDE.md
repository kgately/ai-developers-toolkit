# CLAUDE.md — AI Developer's Toolkit

This file provides guidance for AI assistants (e.g., Claude) working with this repository.

## Repository Overview

**The AI Developer's Toolkit** is a collection of educational demo scripts accompanying the online course by [Matthew Renze](https://matthewrenze.com/courses/ai-developers-toolkit/). The repository demonstrates common AI/ML tasks across multiple cloud providers (Amazon AWS, Google Cloud, Microsoft Azure) and AI paradigms.

There are no automated tests, no build system, and no package manager files (`requirements.txt`, `pyproject.toml`, etc.). Each module is a self-contained educational demo.

## Repository Structure

```
ai-developers-toolkit/
├── 1 - Tabular Data Classification/    # AutoML with AutoKeras + TensorFlow
├── 2 - Sentiment Analysis/             # NLP sentiment via Amazon, Google, Microsoft
├── 3 - Speech Recognition/             # STT via Amazon, Google, Microsoft
├── 4 - Face Detection/                 # Computer vision via Amazon, Google, Microsoft
├── 5 - Activity Recognition/           # Pose classification via Google Teachable Machine
├── 6 - Object Classification/          # Object detection + classification via Microsoft
├── 7 - Reinforcement Learning/         # CartPole RL via Microsoft Bonsai (Inkling)
├── LICENSE                             # MIT License
├── Practice Resources.md               # Links to external AI tools and platforms
└── README.md                           # Course overview
```

Each numbered module directory contains:
- `Instructions.md` — prerequisites and setup steps for that demo
- One or more Python scripts (`.py`) — runnable demo code
- Sample input files (`.jpg`, `.wav`, `.csv`) where applicable
- Sample output files (e.g., `Output.jpg`) where applicable

## Module Details

### 1 - Tabular Data Classification
- **Task**: Binary classification using the Titanic survival dataset
- **Libraries**: `pandas`, `tensorflow`, `autokeras`, `scikit-learn`
- **Approach**: AutoML via `autokeras.StructuredDataClassifier`; train/test split from `Titanic.csv`
- **File**: `Tabular Data Classification with AutoML.py`

### 2 - Sentiment Analysis
- **Task**: Sentence-level sentiment scoring
- **Variants** (5 scripts):
  - `Sentiment Analysis with Amazon Client API.py` — uses `boto3` / AWS Comprehend
  - `Sentiment Analysis with Google Client API.py` — uses `google-cloud-language`
  - `Sentiment Analysis with Google REST API.py` — uses `requests` against the Google NLP endpoint
  - `Sentiment Analysis with Microsoft Client API.py` — uses `azure-ai-textanalytics`
  - `Sentiment Analysis with Microsoft REST API.py` — uses `requests` against Azure Text Analytics v2.1

### 3 - Speech Recognition
- **Task**: Transcribe speech from an audio file (`Input.wav`)
- **Variants** (5 scripts): Amazon, Google (Client + REST), Microsoft (Client + REST)
- **Key library**: `azure-cognitiveservices-speech` for Microsoft Client variant

### 4 - Face Detection
- **Task**: Detect faces in an image (`Input.jpg`) and return bounding box coordinates
- **Variants** (5 scripts): Amazon, Google (Client + REST), Microsoft (Client + REST)
- **Key library**: `azure-cognitiveservices-vision-face` for Microsoft Client variant

### 5 - Activity Recognition
- **Task**: Pose-based activity classification (no-code/low-code)
- **Tool**: Google Teachable Machine (browser-based, no Python)
- **File**: `Activity Recognition with Teachable Machine.tm` — a pre-trained Teachable Machine model

### 6 - Object Classification
- **Task**: Object detection + image classification in a single pipeline
- **Provider**: Microsoft Azure Computer Vision REST API (v3.1)
- **Libraries**: `requests`, `cv2` (OpenCV)
- **File**: `Object Classification with Microsoft.py`
- **Note**: Intentionally splits detection and classification into two separate API calls for educational clarity

### 7 - Reinforcement Learning
- **Task**: CartPole balancing agent
- **Platform**: Microsoft Bonsai (Azure Machine Teaching)
- **Language**: Inkling 2.0 (domain-specific language for Bonsai, not Python)
- **File**: `Reinforcement Learning with Microsoft Bonsai.txt`

## Code Conventions

### Style
- **Language**: Python 3
- **Comment density**: Heavy — every logical step has an inline comment. This is intentional for educational clarity. Do not remove comments.
- **Variable naming**: Explicit and descriptive (`subscription_key`, `endpoint_url`, `image_file_path`)
- **No helper functions**: All logic is written inline (flat scripts, no functions/classes)
- **No error handling**: Scripts are demonstrations; they assume valid inputs and credentials

### Credential Placeholders
API keys and secrets are never committed. Scripts use bracket-style placeholders:
```python
subscription_key = "[your-azure-subscription-key]"
endpoint_url = "https://[your-service-endpoint].cognitiveservices.azure.com/"
aws_access_key_id = "[your-aws-access-key-id]"
```
Google Cloud credentials are loaded from an environment variable pointing to a JSON file:
```python
os.environ['GOOGLE_APPLICATION_CREDENTIALS'] = "C:/Demos/[your-google-app-credentials-file].json"
```
When assisting users, **never hardcode real credentials** and always use placeholder format.

### File Paths
Scripts use hardcoded Windows-style absolute paths:
```python
file_path = "C:/Demos/1 - Tabular Data Classification/Titanic.csv"
```
Users must update these paths to match their local environment before running.

### Script Entry Points
All scripts are top-level (no `if __name__ == "__main__":` guard). They are intended to be run directly:
```bash
python "Sentiment Analysis with Microsoft Client API.py"
```

## Cloud Provider Patterns

| Provider | Auth Pattern | Library Style |
|---|---|---|
| Amazon AWS | `boto3.client(aws_access_key_id=..., aws_secret_access_key=...)` | Client API |
| Google Cloud | `GOOGLE_APPLICATION_CREDENTIALS` env var → JSON key file | Client API or REST |
| Microsoft Azure | `AzureKeyCredential(subscription_key)` or `Ocp-Apim-Subscription-Key` header | Client API or REST |

### Client API vs REST API
Most modules provide two integration styles:
- **Client API**: Uses the provider's official Python SDK (higher-level, typed)
- **REST API**: Uses `requests.post()` directly with JSON bodies and headers (lower-level, shows HTTP details)

Both approaches are functionally equivalent; the REST versions exist to show the underlying HTTP mechanics.

## Setup Instructions (Per Module)

There is no top-level setup. Each module's `Instructions.md` lists its own prerequisites. Common requirements across modules:

| Requirement | Modules |
|---|---|
| Python 3 | All Python demos |
| Azure subscription + resource | 2, 3, 4, 6, 7 |
| Google Cloud project + credentials | 2, 3, 4 |
| AWS account + IAM credentials | 2, 3, 4 |
| `tensorflow` + `autokeras` | 1 |
| `pandas` + `scikit-learn` | 1 |
| `boto3` | 2, 3, 4 |
| `google-cloud-language` | 2 |
| `google-cloud-speech` | 3 |
| `requests` | 2 (REST), 3 (REST), 4 (REST), 6 |
| `azure-ai-textanalytics` | 2 |
| `azure-cognitiveservices-speech` | 3 |
| `azure-cognitiveservices-vision-face` | 4 |
| `opencv-python` (`cv2`) | 6 |

## Development Guidelines for AI Assistants

### What to preserve
- The heavily commented, step-by-step teaching style
- Placeholder format for credentials (`[your-...-key]`)
- Flat script structure (no unnecessary functions/classes)
- Educational naming conventions

### What to update when helping users
- File paths: replace `C:/Demos/...` with the user's actual path
- Credential placeholders: guide users to insert their own real values
- Library versions: consult the provider's current documentation if versions are outdated

### Adding new demos
Follow the existing pattern:
1. Create a new numbered directory: `N - Topic Name/`
2. Add `Instructions.md` listing prerequisites
3. Add one Python script per provider/variant, named `Topic with Provider [API Type].py`
4. Include sample input files in the same directory

### Modifying existing demos
- Maintain the comment style (one comment per step)
- Do not add error handling unless the user explicitly requests it
- Keep scripts self-contained (no imports from sibling modules)

## Git Conventions

- Default branch: `master` (historical), with `main` also present on remote
- No CI/CD pipeline
- No pre-commit hooks
- Commit messages are plain English descriptions (see git log for examples)
- `.gitignore` excludes `.venv` and `.vscode`

## External Resources

- Course homepage: https://matthewrenze.com/courses/ai-developers-toolkit/
- Practice resources: see `Practice Resources.md` for links to AI platforms and model repositories
