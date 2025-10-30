College Marketplace - Mini Project (Prepared for Rutuja Sarpe)
-------------------------------------------------------------

Quick start (run locally):
1. Make sure Python 3 is installed.
2. (Optional but recommended) create a virtual environment:
   python -m venv venv
   source venv/bin/activate   # mac/linux
   venv\Scripts\activate    # windows
3. Install dependencies:
   pip install flask werkzeug
4. Run the app:
   python app.py
5. Open your browser to http://127.0.0.1:5000

Deploy to Render (free):
1. Create a new GitHub repo and push this folder.
2. Sign up at https://render.com and connect GitHub.
3. Create a new Web Service, select the repo.
   Start command: python app.py
4. Deploy and visit the public URL.

Notes:
- Uploaded images are saved to static/uploads/
- The SQLite database file items.db is created automatically in the project root.
- This project is intentionally styled to look like a student project (slightly polished).
