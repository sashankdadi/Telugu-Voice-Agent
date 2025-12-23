# Architecture Overview

1. **User Input**: User speaks in Telugu via Microphone.
2. **STT (Speech-to-Text)**: Google Speech Recognition API converts audio to Telugu text.
3. **Agent Core (Python + Groq)**:
   - The Python script manages the conversation loop.
   - Groq API (Llama-3 model) processes the text to understand intent.
   - The Agent determines if external tools (Database or Logic) are required.
4. **Tools**:
   - `search_schemes`: Retrives scheme details from a local JSON database.
   - `check_eligibility`: Validates user age for scheme eligibility.
5. **Output**:
   - The Agent generates a final response in Telugu.
   - gTTS converts the text to audio.
   - Pygame plays the response back to the user.