# Flutter Mix - Collection of Flutter Applications

This repository contains a collection of Flutter applications, each demonstrating different features and use cases. Each app is organized in its own folder with its own dependencies and configuration.

## 📱 Applications

This repository includes the following Flutter applications:

1. [Account Registration](./Account%20Registration/)
2. [Flutter Store UI](./Flutter%20Store%20UI/)
3. [Quiz App](./Quizz%20App/)
4. [To-Do List](./To-Do%20List/)
5. [Weather App](./weather%20App/)

---

## 🚀 Getting Started

### Prerequisites
- Flutter SDK installed ([Installation Guide](https://flutter.dev/docs/get-started/install))
- Dart SDK (comes with Flutter)
- Android Studio / VS Code with Flutter extensions
- An emulator or physical device for testing

### How to Run Any App

Each app is independent and can be run separately:

1. Navigate to the app's directory:
   ```bash
   cd "Account Registration"
   # or any other app folder
   ```

2. Install dependencies:
   ```bash
   flutter pub get
   ```

3. Run the app:
   ```bash
   flutter run
   ```

**Note**: For the Weather App, you'll need to replace your API key in the `config.dart` file before running.

---

## Account Registration

### Overview
This Flutter application provides various functionalities for users, including login, account registration, and a forgot password feature.

### Features 
* **Login**: Allows users to log in using their credentials.
* **Registration**: Enables users to create a new account with validation for email, password, and course information.
* **Forgot Password**: Provides a way for users to reset their password via email.

### APP Preview
![preview](https://github.com/user-attachments/assets/ac33f5c4-8f81-429c-94a3-7913e23b557f)

**📁 [View App Folder →](./Account%20Registration/)**

---

## Flutter Store UI

### Project Overview
This project represents the frontend for an electronics store app built using Flutter. The app provides users with seamless shopping experiences, including product browsing, cart management, and checkout functionalities.

### Features
1. **Get Started Screen**: Welcomes users and introduces the app.
2. **Login and Registration**: Allows users to create an account or sign in.
3. **Product Screen**: Displays a list of electronics with detailed information.
4. **Cart Screen**: Enables users to view and manage selected products.
5. **Checkout Screen**: Guides users through the purchase process (like: payment method, personal details, etc..).

### Screenshots
![image](Flutter%20Store%20UI/img/1.png)
![image](Flutter%20Store%20UI/img/2.png)
![image](Flutter%20Store%20UI/img/3.png)



**📁 [View App Folder →](./Flutter%20Store%20UI/)**

---

## Quiz App

### Overview
A simple Quiz android app using Flutter.

### Features 
* Accepts Name.
* Calculates the quizzes' score.

### APP Preview
![Preview](https://github.com/user-attachments/assets/5a7c1a2a-6656-4b0e-8bd9-21be86a964bd)

**📁 [View App Folder →](./Quizz%20App/)**

---

## To-Do List

### Overview
A simple TO-DO list android app using Flutter.

### Features 
* Ability to Mark tasks as done.
* Edit each task details.
* Delete Tasks.
* Add new tasks.
* Enter task time manually or using the time picker.
* Edit task time.
* Task completion counter [shows how many tasks out of total tasks are completed].

### APP Preview

**1st Preview**
![1](https://github.com/user-attachments/assets/e13c6285-de09-4b67-b23e-cd51ef35ae07)

**2nd Preview**
![2](https://github.com/user-attachments/assets/3d5abeb3-31e5-4716-97c3-72d785f1097d)

**📁 [View App Folder →](./To-Do%20List/)**

---

## Weather App

### Overview
This Weather Flutter application provides weather in a simple UI for users. Just enter any city's name and the app will fetch the weather for you.

### APP Preview
![weatherApp](https://github.com/user-attachments/assets/bae298bf-2180-4c46-ae66-e07c2fb63cc0)

**Note**: This app requires an API key. Replace your API key in the `config.dart` file before running.

**📁 [View App Folder →](./weather%20App/)**

---

## Project Structure

```
Flutter-mix/
├── Account Registration/
│   ├── lib/
│   ├── pubspec.yaml
│   └── README.md
├── Flutter Store UI/
│   ├── lib/
│   ├── pubspec.yaml
│   └── README.md
├── Quizz App/
│   ├── lib/
│   ├── pubspec.yaml
│   └── README.md
├── To-Do List/
│   ├── lib/
│   ├── pubspec.yaml
│   └── README.md
├── weather App/
│   ├── lib/
│   ├── pubspec.yaml
│   └── README.md
└── README.md (this file)
```


## Resources

- [Flutter Documentation](https://docs.flutter.dev/)
- [Dart Documentation](https://dart.dev/guides)
- [Flutter Cookbook](https://docs.flutter.dev/cookbook)
- [Flutter Samples](https://docs.flutter.dev/cookbook)

