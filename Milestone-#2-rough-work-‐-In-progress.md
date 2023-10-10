# Microservices
WORK IN PROGRESS FOR MILESTONE 2

## Profile
* Some kind of list storing valid PHN
* Able to check against this list to confirm a valid PHN
* See notifications (some kind of notifications. Health history, upcoming appointments, past appointments, results from past appointments like referrals or prescriptions)

**Provided APIs**
* health history: given some identifier of a patient, provide the health history of the patient

**Required APIs**
* patient appointments: required the API from appointments to see the upcoming appointments of a patient (so that this can be displayed on the patient profile for the patient to see)


## Appointments
* Schedule appointments (create update(only doctors???) read delete)
* View when doctors are available (appointment availability)
* View appointment details
* Appointment confirmation -> provides or has space to put contact information. You can give phone number if audio call or get zoom link for video call

**Provided APIs**
* Patient appointment list: given some identifier of a patient, will give back a list of appointments that this patient currently has scheduled. could also provide a history of all appointments of the patient
* Doctor appointment list: given identifier of a doctor, give back list of appointments doctor currently has scheduled. (would probably be used to then figure out when doctors are available to book) (possibility that this should be moved to doctors perspective? although maybe not because this seems more related to appointments rather than doctors)
* Appointment database: will store appointments in some kind of database. CRUD functionality will be implemented to be able to create, read, update, and delete appointments. Appointment would be identified by some id, and using this id could be modified.

**Required APIs**
* doctor availability: might need list of doctors and their base availabilities (when their clinics are open). the open booking slots for a doctor would then be their base availability minus the appointments that they have scheduled

## Doctor perspective
* Doctors can see their patients profiles (past appointments, prescriptions, diagnoses)
* Can take notes on a patient and submit this to their profiles (prescribe patients, diagnose patients)
* Update medical history
* Are able to refer patients (can see list of all specialists available and then choose one to refer the patient to. (the patient then sees this and is able to schedule another appointment using the appointment scheduler.

**Provided APIs**
* Which doctors patients have "access" to - should this go under patient profiles? could be more easily stored with the rest of patient medical history maybe
* Availability per doctor (for appointment scheduling) - this is something that in reality doctors probably wouldn't update themselves, but maybe we ignore that for this project

**Required APIs**
* Patient medical history - read and update


# Rough use case ideas for microservices
1. Log in (separate for doctors and patients???) [profile]
2. Patients view notifications [profile]
3. Doctor can refer patients [doctors perspective]
4. Patients can schedule appointments [appointments]
5. Patients can modify or cancel upcoming appointments [appointments]
6. Doctor can view and add to patients profiles (CRUD) [doctor perspective]

# Use cases
(updated from milestone 1. removed use cases for video call, audio call, and live support chat)

| UC1 | |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Use Case** | 1. Patients should be able to sign in using their PHN and contact information <br>**history** created 9/23/23 Noah Araki |
| **Description** | Patient can sign into website using their PHN and contact information |
| **Actors** | Patients (primary)<br> |
| **Assumptions** | Patient has a valid PHN and contact information |
| **Steps** | 1. Patient opens a web browser <br>2. Patient goes to the website sign in page <br>3. Patient inputs their PHN and contact information into page |
| **Variations** | None |
| **Issues** | How would someone login if they didn't have a valid PHN |

| UC2 | |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Use Case** | 2. Patients should be able to view notifications sent to them <br>**history** created 9/23/23 Noah Araki |
| **Description** | Patients are able to view notifications sent to them by doctors or nurses |
| **Actors** | Patients (primary)<br> |
| **Assumptions** | Patients are able to sign in to their account and navigate to their notifications |
| **Steps** | 1. Patient logins into the website through a web browser <br>2. Patient then navigates the website to find the notification bar <br>3. Patient then clicks each individual message to view them  |
| **Variations** | None |
| **Issues** | What would a patient do if they didn't have a device to access the website |

| UC3 | |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Use Case** | 3. Doctors_video-calls_patients<br>**history** created 09/23/23 Oluwatoni David |
| **Description** | Doctors/Nurses should be able to video-call patients |
| **Actors** | Doctor (primary)<br>Patient |
| **Assumptions** | Patient with a valid Personal Health Number would have signed into the system and they'd have booked an appointment prior to the video call|
| **Steps** | 1. Doctor/Nurse gets notified of appointment with patient<br>2.  Doctor/Nurse signs into the system<br>3. Doctor views patient details<br>4. Doctor starts the video call and waits for the patient to join the call|
| **Variations** | None |
| **Issues** | What would happen if one party didn't hop on the call? |

| UC4 | |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Use Case** | 4. Audio Calls to Patients <br>**history** created 9/24/23 Saxon Forster |
| **Description** | Doctors and Nurses should be able to audio call patients |
| **Actors** | Doctors (primary) <br> Patient |
| **Assumptions** | The patient has registered using a valid PHN and booked an appointment with a doctor. <be> The patient has provided a phone number or has access to a computer.  |
| **Steps** | 1. Doctor signs into the system <br>2. Doctor views the upcoming appointment schedule <br>3. Doctor contacts the patient through their provided contact information <br>4. Patient answers the call |
| **Variations** | **4.** The patient doesn't answer the call, the doctor should call once more |
| **Issues** | What happens if the provided contact information is incorrect? |

| UC5 | |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Use Case** | 5. Virtual Support Chat<br>**history** created 09/23/2023 Tyler Le |
| **Description** | Patients should be able to hop on a virtual support chat with medical professionals |
| **Actors** | Patients (primary) |
| **Assumptions** | Patient has a valid PHN |
| **Steps** | 1. Patient log in to the healthcare system's platform<br>2. Navigate to the virtual support chat feature <br>3. Patient reviews the profile and availability of medical professionals <br>4. Patient and medical professionals can exchange messages, question and information <br> 5. Medical professional also can provide medical advice, support |
| **Variations** | None |
| **Issues** | What would patients do if there no medical professionals were available? |

| UC6 | |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Use Case** | 6. Doctors_Refer_Patients<br>**history** created 09/22/23 Sydney Macdonald |
| **Description** | Doctors should be able to refer patients to another doctor or a specialist |
| **Actors** | Doctor (primary)<br>Patient<br>Referred practitioner |
| **Assumptions** | Doctor is signed into system and has access to patients medical and contact information |
| **Steps** | 1. Doctor decides to refer patient <br>2. Doctor finds other practitioner or specialist in the system <br>3. Doctor fills out referral form <br>4. Doctor sends form to correct location <br>5. Referred practitioner receives the form |
| **Variations** | **#4** If patient is required to take the form to the referred practitioner, Doctor can print it for or send it to them **or**<br> If Doctor is required to send form to the referred practitioner, they can do so using the system |
| **Issues** | How will referred practitioner receive form if it is sent through the system? |

| UC7 | |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Use Case** | 7. Patients_Schedule_for_Referral<br>**history** created 09/23/23 Sydney Macdonald |
| **Description** | Patients should be able to schedule appointments with a referred doctor through the system |
| **Actors** | Patient (primary)<br>Referred practitioner |
| **Assumptions** | Patient is logged in with correct PHN and has been successfully referred to another practitioner |
| **Steps** | 1. Patient locates schedule for referred practitioner on the system<br>2. Patient chooses a date/time and appointment mode that works for them<br>3. Patient reserves date/time in system <br>4. Referred practitioner is notified by system of new appointment |
| **Variations** |  **#4.** If appointment is virtual, system will provide phone number or video call link to referred practitioner and patient as necessary **or** <br>If appointment is in-person system will provide location to patient |
| **Issues** | How does system notify referred practitioner of appointment? How is patient given appointment details to confirm with or remind them? |

