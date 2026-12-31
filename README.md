# 📷 Instaparse
 
**A photo-sharing iOS app with user accounts and a cloud-backed feed, inspired by Instagram and BeReal.**
 
Create an account, pick a photo, add a caption, and share it to a live feed. Accounts and posts are stored on a [Parse Server](https://www.back4app.com/) hosted by Back4App, so they are available from any device running the app.
 
<p align="center">
  <img src="demo.gif" alt="Instaparse demo: logging in, creating a post, and viewing the feed" width="300">
</p>
 
## ✨ Features
 
- 🔐 **Sign up:** create an account with a username, email, and password
- 🔑 **Log in and log out:** authenticate an account and end the session
- 🔄 **Persisted login:** stay logged in across app restarts
- 🖼️ **Photo picker:** choose an image from your photo library
- ✍️ **Create a post:** attach a caption and share it
- 📱 **Live feed:** view all posts, newest first
 
## 🛠️ Tech Stack
 
| Area | Technology |
|---|---|
| Language | Swift |
| Backend | Parse Server (Back4App) |
| SDK | Parse Swift |
| IDE | Xcode |
 
## 💡 Skills Demonstrated
 
- User authentication and session persistence
- Uploading images and saving data to a cloud database
- Querying and sorting remote data for a feed
- Integrating a third-party SDK into an iOS app
 
## 🚀 Getting Started
 
**Requirements:** a Mac with Xcode and a free Back4App account.
 
1. Clone the repository:
   ```bash
   git clone https://github.com/YourAznGurl/instaparse.git
   ```
2. Open the `.xcodeproj` file in Xcode.
3. Create an app on Back4App.
4. In the code where `ParseSwift` is initialized, enter your app's **Application ID** and **Client Key**.
5. Choose an iPhone simulator and press **⌘R**.
 
## 👩‍💻 Author
 
**Ena Tarumi**
Computer Science student at Florida Atlantic University
 
[LinkedIn](https://www.linkedin.com/in/yourazngurl/) · [GitHub](https://github.com/YourAznGurl)
 
## 📄 License
 
Copyright 2026 Ena Tarumi. Licensed under the [Apache License 2.0](LICENSE).
 
---
 
*Created as part of the CodePath iOS Development course.*
 
