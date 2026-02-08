# Mashup
https://colab.research.google.com/drive/17cZJAPeYyA0Re0z4IX4CzCQok0FKBnhj?usp=sharing
# Program 2: Web Service for Mashup

## 1. Introduction

This program implements a **web-based mashup service** that allows users to generate an audio mashup from YouTube videos through a simple web interface. Unlike Program 1 (command-line based), this application exposes the mashup functionality as a **web service**.

The user provides input parameters via an HTML form, and the system automatically:

* Downloads YouTube videos
* Converts them into audio
* Cuts the required duration
* Merges them into a single audio file
* Compresses the output into a ZIP file
* Sends the result to the user via email

---

## 2. Objective

The main objective of this program is to demonstrate:

* Development of a **web service using Python**
* Integration of multiple third-party services (YouTube, email)
* Use of **modelling and mashup concepts** in a service-oriented architecture

---

## 3. Technologies and Libraries Used (PyPI)

All external libraries used in this project are available on **pypi.org**.

| Component              | Library        |
| ---------------------- | -------------- |
| Web framework          | Flask          |
| YouTube video download | yt-dlp         |
| Audio processing       | pydub          |
| Email handling         | smtplib, email |
| Media conversion       | ffmpeg         |

---

## 4. System Architecture

The web service follows a client–server model:

1. **Client (Browser)**

   * User fills the HTML form
   * Submits singer name, number of videos, duration, and email ID

2. **Server (Flask Web Service)**

   * Receives and validates user input
   * Executes mashup logic
   * Sends the output file via email

---

## 5. User Interface Description

The web interface contains the following fields:

* **Singer Name** – Name of the singer to search on YouTube
* **Number of Videos** – Total videos to be downloaded (must be > 10)
* **Duration (seconds)** – Duration of audio to be extracted from each video (must be > 20 seconds)
* **Email ID** – Valid email address to receive the output file

A submit button triggers the mashup process.

---

## 6. Input Validation

The application performs the following validations:

* Checks that all fields are filled
* Ensures number of videos > 10
* Ensures duration > 20 seconds
* Validates email ID format using regular expressions

Invalid inputs result in an appropriate error message displayed to the user.

---

## 7. Methodology

### Step-by-Step Workflow

1. User submits the web form
2. Server validates input parameters
3. YouTube videos are searched and downloaded using `yt-dlp`
4. Each video is converted into audio format
5. First Y seconds of each audio file are extracted
6. All audio clips are merged into a single audio file
7. The final audio file is compressed into a ZIP archive
8. The ZIP file is sent to the user via email

---

## 8. Output Description

* **Output File**: `output.zip`
* **Contents**: A single merged audio file (`mashup.mp3`)
* **Delivery Method**: Sent as an email attachment to the provided email ID

---

## 9. Email Delivery

The system uses SMTP to send emails.

* Gmail SMTP server is used
* Authentication is done using an **App Password**
* Email contains the ZIP file as an attachment

> Note: For security reasons, credentials are configurable and not hard-coded for deployment environments.

---

## 10. How to Run the Application

1. Install required dependencies
2. Run the Flask application using:

   ```
   python app.py
   ```
3. Open the provided URL in a web browser
4. Fill in the form and submit
5. Check the provided email ID for the ZIP file

---

## 11. Error Handling

* Invalid input values are handled gracefully
* Incorrect email format is rejected
* Server-side exceptions are minimized using validation checks

---

## 12. Conclusion

This program successfully demonstrates how a **web service mashup** can be implemented using Python. By integrating multiple services and libraries, the application provides a fully automated solution for generating and delivering multimedia mashups.

The project highlights the practical use of:

* Web services
* Mashup architecture
* Third-party APIs
* Multimedia processing

---

## 13. Future Enhancements

* Add progress indicator for long-running tasks
* Support multiple output formats
* Deploy on a cloud platform
* Add user authentication

---

**End of README**
