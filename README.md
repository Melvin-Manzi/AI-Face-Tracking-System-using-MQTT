Face Recognition & Locking with ArcFace ONNX and 5-Point Alignment

A research-focused, CPU-based face recognition system built for clarity, stability, and real-world deployment on laptops without GPU acceleration. It uses ArcFace ONNX embeddings with precise 5-point facial landmark alignment, and extends beyond recognition with face locking, real-time action detection, and persistent behavior logging.

Originally based on “Face Recognition with ArcFace ONNX and 5-Point Alignment” by Gabriel Baziramwabo (Rwanda Coding Academy), and extended with identity tracking and behavior analysis features.

------------------------------------------------------------
OVERVIEW
------------------------------------------------------------

This system provides accurate, real-time face recognition using a modular CPU-first pipeline. It includes:

- ArcFace ONNX embeddings (512-dimensional, L2-normalized)
- Haar cascade face detection
- MediaPipe 5-point landmark alignment
- Threshold-based open-set recognition
- Persistent database storage (JSON + NPZ)

Each stage is modular and independently testable.

------------------------------------------------------------
CORE FEATURES
------------------------------------------------------------

FACE RECOGNITION

- CPU-only inference (no GPU required)
- 5-point facial alignment (eyes, nose, mouth corners)
- 512-D ArcFace embeddings
- Multi-face real-time recognition
- Automatic rejection of unknown identities
- Threshold evaluation using FAR/FRR analysis
- Persistent embedding database

FACE LOCKING (EXTENDED FEATURE)

Once a registered identity appears, the system:

1. Recognizes the person
2. Locks onto their face
3. Tracks them across frames
4. Detects facial actions in real time
5. Logs behaviors to timestamped history files

State machine:
SEARCHING → LOCKED → LOST

Includes automatic recovery and timeout protection.

------------------------------------------------------------
ACTION DETECTION
------------------------------------------------------------

While locked onto a face, the system detects:

- Eye blinks
- Head movement (left/right)
- Smiles or laughter
- Distance changes from the camera

Example log output:

[00:00:05.234] BLINK       | Eye blink detected | conf=0.85 | val=0.45
[00:00:06.567] MOVE_RIGHT  | Head movement right (12.5px) | conf=0.92 | val=12.5
[00:00:07.890] SMILE       | Smile detected (ratio: 1.15) | conf=0.88 | val=1.15

------------------------------------------------------------
SYSTEM ARCHITECTURE
------------------------------------------------------------

ENROLLMENT PIPELINE

Camera Frame
→ Haar Face Detection
→ MediaPipe 5-Point Landmarks
→ Face Alignment (112x112)
→ ArcFace ONNX Embedding (512-D)
→ L2 Normalization
→ Mean Pooling (multiple samples)
→ Database Storage (face_db.npz)

RECOGNITION PIPELINE

Camera Frame
→ Face Detection
→ Landmark Extraction
→ Alignment
→ Embedding Extraction
→ L2 Normalization
→ Cosine Distance to Database
→ Threshold Decision
→ Accept / Reject + Display Label

FACE LOCKING PIPELINE

Camera Frame
→ Recognition
→ State Machine (SEARCHING → LOCKED → LOST)
→ Action Detection
→ Behavior Logging
→ Persistent File Storage

------------------------------------------------------------
KEY TECHNICAL CONCEPTS
------------------------------------------------------------

5-Point Alignment:
- Extracts left eye, right eye, nose tip, left mouth, right mouth
- Applies similarity transform (rotation, scale, translation)
- Produces consistent 112x112 aligned face input
- Reduces intra-class variance

L2 Normalization:
- Embedding divided by its L2 norm
- Produces unit-length vector (norm = 1.0)
- Enables cosine similarity comparison

Cosine Distance:
distance = 1 - cosine_similarity
Range: 0 (identical) to 2 (opposite)
Typical threshold ≈ 0.34 (≈ 0.66 similarity)

------------------------------------------------------------
SYSTEM REQUIREMENTS
------------------------------------------------------------

- Python 3.9+ (tested on 3.11)
- macOS, Linux, or Windows
- Webcam required
- 2GB+ RAM recommended
- ~500MB storage for model and dependencies

No GPU required.

------------------------------------------------------------
WORKFLOW SUMMARY
------------------------------------------------------------

1. Validate camera access
2. Test face detection
3. Test 5-point landmarks
4. Test alignment
5. Verify ArcFace embedding extraction
6. Enroll identities (15–30 samples per person recommended)
7. Evaluate threshold (FAR/FRR analysis)
8. Start live recognition
9. Enable face locking for behavioral tracking

------------------------------------------------------------
DATABASE STRUCTURE
------------------------------------------------------------

face_db.npz
- Stores name → 512-D L2-normalized embedding vectors

face_db.json
- Stores metadata (timestamps, sample counts, names)

data/face_histories/
- Stores timestamped action logs for locked sessions

------------------------------------------------------------
CONFIGURATION
------------------------------------------------------------

Recognition strictness can be adjusted by modifying the cosine distance threshold:

Lower threshold  → stricter (fewer false accepts)
Higher threshold → more lenient (fewer false rejects)

The modular architecture allows replacing any stage independently (detector, aligner, embedder, matcher).

------------------------------------------------------------
PERFORMANCE
------------------------------------------------------------

- ~10–20 FPS on CPU
- ~95%+ verification accuracy at 1% FAR with quality enrollment
- Tested with 100+ identities
- GPU acceleration possible via ONNX Runtime CUDA provider
- Mobile deployment possible via ONNX Runtime Mobile or model conversion

------------------------------------------------------------

This system transforms a traditional face recognition pipeline into a full identity tracking and behavioral analytics platform — entirely CPU-powered and deployment-ready.

Start with installation and module validation, then move to enrollment and real-time tracking.
