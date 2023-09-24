# Use Cases for Electronic Health Record System

### Use Case Diagrams
![Use Case Diagram with Patient as Primary Actor](https://github.com/uvic-teach/project-m1-team10/blob/main/Use%20Case%20Diagram/Use%20Case%20Diagram%20Patient%20Primary%20Actor.drawio.png)

![Use Case Diagram with Doctor as Primary Actor](https://github.com/uvic-teach/project-m1-team10/blob/main/Use%20Case%20Diagram/Use%20Case%20Diagram%20Doctor%20Primary%20Actor.drawio.png)

### Use Case Descriptions
| UC0 | |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Use Case** | Patients should be able to sign in their PHN and contact information <br>**history** created mm/dd/yy Name |
| **Description** | Description |
| **Actors** | Patients (primary)<br>Person 2 |
| **Assumptions** | assumptions i guess |
| **Steps** | 1. step 1 <br>2. step 2 <br>3. etc |
| **Variations** (optional) | none |
| **Non-functional** (optional) | none |
| **Issues** | issues |

| UC1 | |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Use Case** | Patients should be able to sign in using their PHN and contact information <br>**history** created 9/23/23 Noah Araki |
| **Description** | Patient can sign into website using their PHN and contact information |
| **Actors** | Patients (primary)<br> |
| **Assumptions** | Patient has a valid PHN and contact information |
| **Steps** | 1. Patient opens a google browser <br>2. Patient goes to the website sign in page <br>3. Patient inputs their PHN and contact information into page |
| **Variations** (optional) | none |
| **Non-functional** (optional) | none |
| **Issues** | How would someone login in if they didn't have a valid PHN |

| UC2 | |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Use Case** | 2. Doctors_video-calls_patients<br>**history** created 09/23/23 Oluwatoni David |
| **Description** | Doctors/Nurses should be able to video-call patients |
| **Actors** | Doctor (primary)<br>Patient |
| **Assumptions** | Patient with a valid Personal Health Number would have signed into the system and they'd have booked an appointment prior to the video call|
| **Steps** | 1. Doctor/Nurse gets notified of appointment with patient<br>2.  Doctor/Nurse signs into the system<br>3. Doctor views patient details<br>4. Doctor starts the video call and waits for the patient to join the call|
| **Variations** (optional) | none |
| **Non-functional** (optional) | none |
| **Issues** | What would happen if one party didn't hop on the call? |

| UC3 | |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Use Case** | Patients should be able to view notifications sent to them <br>**history** created 9/23/23 Noah Araki |
| **Description** | Patients are able to view notifications sent to them by doctors or nurses |
| **Actors** | Patients (primary)<br> |
| **Assumptions** | Patients are able to sign in to their account and navigate to their notifications |
| **Steps** | 1. Patient logins into the website through a google browser <br>2. Patient then navigates the website to find the notification bar <br>3. Patient then clicks each individual message to view them  |
| **Variations** (optional) | none |
| **Non-functional** (optional) | none |
| **Issues** | What would a patient do if they didn't have a device to access the website |

| UC4 | |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Use Case** | Audio Calls to Patients <br>**history** created 9/24/23 Saxon Forster |
| **Description** | Doctors and Nurses should be able to audio call patients |
| **Actors** | Doctors (primary) <br> Patient |
| **Assumptions** | The patient has registered using a valid PHN and booked an appointment with a doctor. <be> The patient has provided a phone number or has access to a computer.  |
| **Steps** | 1. Doctor signs into the system <br>2. Doctor views the upcoming appointment schedule <br>3. Doctor contacts the patient through their provided contact information <br>4. Patient answers the call |
| **Variations** (optional) | **4.** The patient doesn't answer the call, the doctor should call once more |
| **Non-functional** (optional) | none |
| **Issues** | What happens if the provided contact information is incorrect? |

| UC5 | |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Use Case** | Virtual Support Chat<br>**history** created 09/23/2023 Tyler Le |
| **Description** | Patients should be able to hop on virtual support chat with medical professionals |
| **Actors** | Patients (primary) |
| **Assumptions** | Patient has a valid PHN |
| **Steps** | 1. Patient log in to the healthcare system's platform<br>2. Navigate to the virtual support chat feature <br>3. Patient reviews the profile and availability of medical professionals <br>4. Patient and medical professionals can exchange messages, question and information <br> 5. Medical professional also can provide medical advice, support |
| **Variations** (optional) | none |
| **Non-functional** (optional) | none |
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