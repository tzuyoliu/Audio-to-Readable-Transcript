# AI Audio Transcriber with Google Translation

A simple and powerful Python tool based on Google Colab to transcribe audio/video files using OpenAI's **Whisper** and translate the output into perfect **Traditional Chinese** via Google Translate.

Perfect for transcribing dual-language meeting minutes, K-pop songs, or even long live streams!

---

## 🚀 Features

*   **Multi-Language Support:** Handles Korean, English, and Chinese mixed audio.
*   **Smart Anti-Hallucination:** Optimized to ignore heavy background music and focus on voices.
*   **Google Translate Integration:** Translates English to accurate Traditional Chinese automatically without messy simplified characters.
*   **Automatic File Download:** Generates and downloads a clean `.txt` file with proper timestamps and Taiwan timezone (GMT+8) filename formatting.

---

## 🛠️ How to Use (Step by Step)

### Step 1: Initialize the Environment
Run the first block to install the required Python packages (`openai-whisper`, `deep_translator`, etc.) and load the Whisper `medium` model into your GPU/CPU device.

### Step 2: Upload Your File & Select Mode
Click the upload button to choose your audio/video file (supports `.mp3`, `.wav`, `.mp4`, `.m4a`). Then, input a mode number:
*   `[1]` Korean-English Dual ➡️ English Transcript + Traditional Chinese Translation
*   `[2]` Korean-English-Chinese Mixed ➡️ English Transcript + Traditional Chinese Translation
*   `[3]` Full English ➡️ English Transcript + Traditional Chinese Translation
*   `[4]` Chinese-English Mixed ➡️ Original Audio Transcript (No translation)
*   `[5]` Pure Korean ➡️ Original Korean Transcript (No translation)

### Step 3: Run AI Transcription
The AI will process the audio, filter out background noise/music loop glitches, and translate the text using the Google Translate API.

### Step 4: Export Result
The script will automatically generate a formatted `.txt` file and trigger a browser download.

---

## 📦 Key Python Packages Used

*   `openai-whisper`: For advanced speech-to-text AI transcription.
*   `deep_translator`: For seamless connection to Google Translate.
*   `torch`: To enable GPU hardware acceleration (`cuda`) for faster processing.
*   `pytz`: To handle precise Taiwan timezones for saving files.

---
Thank you and hope you enjoy it!
