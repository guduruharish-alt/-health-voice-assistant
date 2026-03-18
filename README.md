# Emergency Voice Health Assistant

## Project Overview

Emergency Voice Health Assistant is a web application that helps users quickly find nearby hospitals by using voice input. During medical emergencies, people may panic and struggle to type or search for hospitals manually. This application allows users to simply speak their symptoms, converts the voice into text, and provides quick access to nearby hospitals.

The goal of this project is to create a simple and accessible voice-based assistant that can guide users toward medical help during emergency situations.

## Problem Statement

Medical emergencies such as chest pain, breathing difficulty, or sudden dizziness require immediate attention. Many people lose valuable time searching for hospitals or trying to understand their symptoms. Traditional health apps require typing and manual searching, which can be difficult during emergencies. Therefore, there is a need for a voice-based system that allows users to quickly communicate their symptoms and find nearby medical assistance.

## Proposed Solution

The Emergency Voice Health Assistant provides a voice interaction system where users can speak their health problem. The application converts speech into text using the browser's speech recognition technology. Based on the input, the application helps users find nearby hospitals using Google Maps search. This reduces the time needed to locate medical help.

## Features

* Voice input using microphone
* Speech-to-text conversion
* Display of recognized symptoms
* Quick access to nearby hospitals through Google Maps
* Simple and user-friendly interface

## Technology Stack

Frontend:

* React (Vite)

Voice Processing:

* Web Speech API

Mapping:

* Google Maps search

Development Tools:

* Node.js
* Git
* VS Code

## How It Works

1. User opens the web application.
2. User clicks the microphone button.
3. The system listens to the user’s voice.
4. The spoken symptom is converted into text.
5. The application displays the text on the screen.
6. The user can click a button to find nearby hospitals through Google Maps.

## Project Structure

healthassistent
│
├── src
│   ├── App.jsx
│   └── main.jsx
│
├── public
│
├── package.json
│
└── README.md

## Future Improvements

* Integration with AI for automatic symptom analysis
* Display nearby hospitals directly inside the application
* Voice response guidance for emergency situations
* SOS emergency alert feature
* Integration with ambulance or emergency contact services

## Conclusion

The Emergency Voice Health Assistant demonstrates how voice technology can help users respond quickly during health emergencies. By simplifying the process of describing symptoms and locating hospitals, this project aims to improve accessibility and reduce delays in seeking medical assistance.

## Author

Teja
B.Tech Student
