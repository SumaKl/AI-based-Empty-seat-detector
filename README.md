Empty seat detector

Core features to include

• Virtual mouse navigation: Moves the on-screen cursor smoothly by tracking the index fingertip or head movements, using coordinate smoothing to prevent jitter.
• Click and drag actions: Performs left-click, right-click, double-click, and drag-and-drop using specific finger gestures (such as pinching the thumb and index finger together).
• Scrolling and window management: Scrolls web pages up or down, switches tabs, minimizes windows, or navigates presentation slides using two-finger swipes or hand tilts.
• System shortcuts: Adjusts screen brightness and system volume dynamically based on the distance between two fingers, or captures screenshots with a fist gesture.
• Voice-assisted commands: Executes text typing (dictation), opens applications, or triggers hotkeys via spoken commands alongside hand gestures.
• On-screen visual feedback: Displays a live camera feed with hand skeleton overlays, active mode indicators, and FPS counters for easy calibration.


Technologies Used

• Python – Core programming language
• OpenCV – Webcam video capture and real-time image processing
• MediaPipe – AI-based hand landmark and gesture tracking
• NumPy – Mathematical calculations and coordinate mapping
• PyAutoGUI – Virtual mouse movement, clicks, scrolling, and hotkeys
• Pynput / AutoPy – Low-level input control and cursor smoothing
• Pycaw – System audio and volume control
• Screen-Brightness-Control – Screen brightness adjustment
• SpeechRecognition / Whisper – Voice command recognition
• Pyttsx3 – Offline text-to-speech voice feedback
• Tkinter / CustomTkinter – Graphical user interface (GUI) for controls and settings
• Webcam & Microphone – Hardware sensors for visual and audio input
