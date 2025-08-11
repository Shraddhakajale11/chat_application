# Real_Time_chat_application
## ✨ Features
- **Instant messaging** without page refresh
- **User authentication** (login/signup)
- **Active status** tracking (last seen)
- **Search functionality** for users
- **Time-ago** display for messages

## 🚀 Quick Start

### Requirements
- PHP 7.4+
- MySQL 5.7+

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/real-time-chat-app.git
### Project structure
php-chat-app/
├── .db/
│   └── chat_app_db.sql
├── app/
│   ├── ajax/
│   │   ├── getMessages.php
│   │   ├── insert.php
│   │   ├── search.php
│   │   └── update_last_seen.php
│   ├── helpers/
│   │   ├── chat.php
│   │   ├── conversations.php
│   │   ├── last_chat.php
│   │   ├── opened.php
│   │   ├── timeAgo.php
│   │   └── user.php
│   └── http/
│       ├── auth.php
│       ├── signup.php
│       └── db.conn.php
├── css/
│   └── style.css
├── img/
├── uploads/          # Empty (gitignored)
├── chat.php
├── home.php
├── index.php
├── logout.php
├── signup.php
├── README.md
└── .gitignore


#Signup

<img width="1657" height="754" alt="image" src="https://github.com/user-attachments/assets/647f328c-6bf5-4687-aa2b-dd56decf7f80" />


#Login 

<img width="1625" height="892" alt="image" src="https://github.com/user-attachments/assets/caa50dec-35d3-41b0-9fd8-47cc716dad25" />


#search

![Uploading image.png…]()



#conversation

![Uploading image.png…]()




## Conclusion
The Real time Chat Application successfully meets the primary requirements of real-time text messaging between users. Through functional and GUI testing, the application has been validated for user authentication, message handling, and database storage. The interface is responsive and user-friendly, ensuring seamless communication. Security measures such as password hashing and input validation have been implemented to prevent common vulnerabilities. The project is well-structured and can be further enhanced with additional features.


