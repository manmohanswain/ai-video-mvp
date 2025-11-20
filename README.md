# AI Video MVP (Free-Stack Prototype)


End-to-end prototype for an AI video generation website using only free tools:


- Story: Ollama (Llama 3) or mock output
- TTS: Coqui TTS
- Video: CogVideoX / AnimateDiff via Google Colab (manual step)
- Merge: FFmpeg
- Frontend: Next.js
- Backend: FastAPI


## Prerequisites


- Python 3.10+
- Node.js 18+
- FFmpeg
- Git
- (Optional) Ollama installed and `ollama` in PATH
- (Optional) Coqui TTS


---


## Backend Setup


```bash
cd backend
python -m venv .venv
source .venv/bin/activate # Windows: .venv\Scripts\activate
pip install -r requirements.txt


# run dev server
uvicorn main:app --reload --port 8000