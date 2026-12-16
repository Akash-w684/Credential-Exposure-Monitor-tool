
# Credential Exposure Monitor Tool

Overview

Credential Exposure Monitor Tool is a cybersecurity project designed to detect and monitor exposed credentials from leaked datasets. The system helps users identify whether an email or credential has appeared in known breach records.

Features
- Search for exposed credentials
- Breach history tracking
- Simple web interface using Flask
- Stores breach records in SQLite database
- Displays breach results dynamically
- History page for previous searches

Technologies Used
- Python
- Flask
- SQLite
- HTML/CSS
- CSV Data Handling

Project Structure
Credential_Exposure_Monitor_tool/

├── app.py

├── breaches.csv

├── database.db

├── templates/

│   ├── index.html

│   ├── result.html

│   └── history.html

└── README.md

Installation & Setup
1. Clone Repository
git clone https://github.com/Akash-w684/Credential_Exposure_Monitor_tool.git

2. Navigate to Project Folder
cd Credential_Exposure_Monitor_tool

3. Install Dependencies
pip install flask pandas

4. Run the Application
python app.py

Usage
1. Start the Flask server
2. Open browser: http://127.0.0.1:5001<img width="1920" height="1080" alt="Screenshot 2026-12-16 191328" src="https://github.com/user-attachments/assets/e581e3c2-3a64-44f4-933d-420c049a396a" />

3. Enter an email or credential
4. View breach exposure results<img width="1920" height="1080" alt="Screenshot 2026-12-16 191433" src="https://github.com/user-attachments/assets/e81eb4a2-4588-42d1-809c-f9064dd8f40a" />
5. View History Tab to see the History <img width="1920" height="1080" alt="Screenshot 2026-12-16 191817" src="https://github.com/user-attachments/assets/875deee3-819f-4148-a92e-07fa55ccff02" />
<img width="955" height="980" alt="Screenshot 2026-12-16 191752" src="https://github.com/user-attachments/assets/1ff3dd74-f97c-4cc7-b647-a9a3d185b5c7" />

Security Note
This project is developed for educational and cybersecurity awareness purposes only. No real credentials should be exposed or misused.

Future Improvements
- Real-time breach API integration
- Dark web monitoring support
- Email alert notifications
- Improved dashboard visualization
- Authentication system

Author

Akash Wavhal

