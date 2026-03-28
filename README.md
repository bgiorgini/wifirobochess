# WiFiRoboChess ♟️🤖

**WiFiRoboChess** is a multidisciplinary robotics project merging 3D printing, Gemini AI, and Lichess to bring physical chess boards to life. It serves as a personal journey to master robotics, AI integration, and digital manufacturing while enjoying the passion of chess.

## 1. Vision
The goal is to create a "living" chessboard where each piece is an independent robotic agent. This allows for:
* **Remote Play:** Connecting with friends worldwide through Lichess, with moves reflected physically on the board.
* **AI Coaching:** Leveraging Gemini AI as a real-time grandmaster coach.
* **Open Hardware:** An accessible platform for the 3D printing and maker community.

## 2. Technical Stack (MVP)
* **Microcontroller:** ESP32-WROOM-32 (Wi-Fi enabled).
* **Locomotion:** 2WD DC Motor Chassis with optical speed encoders (LM393).
* **Intelligence:** Gemini 1.5 Pro via API for tactical analysis and natural language interaction.
* **Platform:** Lichess Board API for global connectivity.

## 3. How it Works
1. **The Brain:** A Python-based backend monitors Lichess game states and consults Gemini for strategic advice.
2. **The Command:** Coordinates (e.g., "E2E4") are translated into specific motor pulses.
3. **The Movement:** The ESP32 receives instructions via WebSockets/HTTP and moves the piece using encoder feedback for precision.
