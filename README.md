# 🏥 Hospital Management Android App (Java + Firebase)

This is a **Hospital Management App** built in **Java** for Android devices.  
It provides a complete hospital management solution for **patients** and **doctors**, with seamless authentication, appointment management, medical records storage, and prescription handling — all powered by **Firebase services**.


## 🚀 Features

### 👩‍⚕️ Patient Side
- **Sign In / OTP Verification**
  - Login using mobile number and OTP with **Firebase Authentication**.
- **Create Patient Profile**
  - Profile details stored securely in **Firebase Firestore**.
- **Navigation Drawer with Fragments**
  - Smooth navigation with multiple fragments for hospital services.

#### Patient Fragments:
- **Home Fragment**
  - Quick access buttons:
    - 🚑 **Call Ambulance** – Quickly call an ambulance.  
    - 📅 **Book Appointment** – Opens booking screen.  
    - 👨‍⚕️ **Find Doctors** – Browse list of doctors with name, qualifications & specialization.  
    - 💊 **View Prescriptions** – Access your prescriptions.  
    - 🧾 **Medical Records** – View and manage medical files (X-rays, reports, etc.).
- **Appointment Fragment**
  - View all your booked appointments.  
  - Floating Action Button ➕ to book new appointments.  
  - Data stored in **Firestore**.
- **Prescription Fragment**
  - View doctor prescriptions.  
  - Add new prescriptions.  
  - Stored in **Firestore**.
- **Upload Documents Fragment**
  - Upload medical files (images, records, reports).  
  - Stored in **Firebase Storage**.
- **Edit Profile Fragment**
  - Update your patient profile.
- **Blog**
  - Opens hospital blog page.
- **Contact Us**
  - Opens hospital contact page.
- **About Developer**
  - Information about the developer of the app.
- **Log Out**
  - Log out current session.

---

### 👨‍⚕️ Doctor Side
- **Doctor Login**
  - Sign in using username and password.
- **Doctor Dashboard with Fragments**

#### Doctor Fragments:
- **Approve Appointments Fragment**
  - Review appointment requests.  
  - Accept / reject based on availability.
- **Pending Appointments Fragment**
  - View pending appointments.  
  - Call / message patients directly.
- **Completed Appointments Fragment**
  - Access completed appointments with details.
- **Patients Prescriptions Fragment**
  - View patient prescriptions.  
  - Add or edit medicines, dosage, duration, etc.
- **Log Out**
  - Secure logout option.

---

## 🛠️ Tech Stack

- **Language:** Java  
- **Framework:** Android (min SDK 21 → Android 5.0 Lollipop and above)  
- **Backend:** Firebase (Firestore, Authentication, Storage)  
- **UI:** Navigation Drawer + Fragments + Material Design Components  

---

## 📂 Project Structure

HospitalManagementApp/
│
├── app/src/main/java/com/example/hospitalmanagement/
│ ├── activities/ # Activities (Login, MainActivity, etc.)
│ ├── fragments/ # All fragments (Patient + Doctor)
│ ├── adapters/ # RecyclerView adapters
│ ├── models/ # Data models (User, Appointment, Prescription, etc.)
│ └── utils/ # Utility classes
│
├── res/
│ ├── layout/ # XML layouts
│ ├── drawable/ # Icons, images
│ └── values/ # colors.xml, strings.xml, styles.xml
│
└── AndroidManifest.xml


---

## 🏗️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/Hospital-Management-Android-App-in-Java.git
2. Open in Android Studio.

3. Configure your Firebase project:

   -Enable Firebase Authentication (Phone number).

   -Set up Firestore Database.

   -Enable Firebase Storage for file uploads.

   -Download and add google-services.json to the /app folder.

4. Build & run the app on emulator or device.

