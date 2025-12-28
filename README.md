# SkillsProgress - Skills Tracking Platform

A comprehensive web application for tracking your learning journey, managing skills, and visualizing progress with certificates.

## 🚀 Features

- **User Authentication**: Secure login/signup system
- **Skills Management**: Add, track, and categorize your skills
- **Progress Tracking**: Visual progress bars and analytics
- **Certificates**: Automatic certificate generation for completed skills (100%)
- **Goal Setting**: Set and track learning goals
- **Responsive Design**: Works on desktop and mobile devices
- **PDF Export**: Download certificates as PDF

## 🛠️ Technologies Used

- **Backend**: Python Flask
- **Database**: SQLite
- **Frontend**: HTML5, CSS3, JavaScript
- **Styling**: Tailwind CSS, Custom CSS
- **Icons**: Font Awesome
- **PDF Generation**: Browser print functionality

## 📦 Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/skillsprogress.git
cd skillsprogress
```

2. Install dependencies:
```bash
pip install flask werkzeug
```

3. Run the application:
```bash
python app.py
```

4. Open your browser and navigate to `http://localhost:8000`

## 🎯 Usage

1. **Sign Up**: Create a new account
2. **Add Skills**: Navigate to Skills page and add your skills
3. **Track Progress**: Update your progress as you learn
4. **View Analytics**: Check your progress overview
5. **Earn Certificates**: Complete skills to 100% to earn certificates
6. **Manage Profile**: Update your personal information

## 📁 Project Structure

```
skillsprogress/
├── app.py                 # Main Flask application
├── database.db           # SQLite database (auto-generated)
├── static/
│   ├── css/
│   │   └── index.css     # Custom styles
│   └── img/
│       ├── logo.png      # Platform logo
│       └── favicon.png   # Favicon
└── templates/
    ├── base.html         # Base template
    ├── index.html        # Home page
    ├── login.html        # Login page
    ├── signup.html       # Registration page
    ├── skills.html       # Skills management
    ├── progress.html     # Progress overview
    ├── profile.html      # User profile
    └── logout.html       # Logout confirmation
```

## 🎨 Color Scheme

- Primary: #ccff33 (Lime Green)
- Secondary: #000000 (Black)
- Background: #ffffff (White)
- Text: #374151 (Gray)

## 🔧 Configuration

The application uses the following default settings:
- Port: 8000
- Debug Mode: Enabled (disable for production)
- Secret Key: Change in production

## 📝 Database Schema

### Users Table
- id (Primary Key)
- name
- email (Unique)
- password (Hashed)
- bio

### Skills Table
- id (Primary Key)
- user_id (Foreign Key)
- skill_name
- level (Beginner/Intermediate/Advanced/Expert)
- category
- Progress (0-100%)
- gool (Learning goal)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📄 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

Created with ❤️ for learning and skill development

## 🔮 Future Enhancements

- [ ] Advanced analytics and charts
- [ ] Social features (share progress)
- [ ] Mobile app
- [ ] Integration with learning platforms
- [ ] Team/organization features
- [ ] Advanced certificate customization
- [ ] Email notifications
- [ ] Data export/import

---

**Happy Learning! 🎓**"# SkillsUp" 
