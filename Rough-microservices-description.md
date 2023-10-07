# Microservices

## Profile
* Some kind of list storing valid PHN
* Able to check against this list to confirm a valid PHN
* See notifications (some kind of notifications. Health history, upcoming appointments, past appointments, results from past appointments like referrals or prescriptions)

**Provided APIs**
* ...

**Required APIs**
* ...


## Appointments
* Schedule appointments (create update(only doctors???) read delete)
* View when doctors are available (appointment availability)
* View appointment details
* Appointment confirmation -> provides or has space to put contact information. You can give phone number if audio call or get zoom link for video call

**Provided APIs**
* ...

**Required APIs**
* ...


## Doctor perspective
* Doctors can see their patients profiles (past appointments, prescriptions, diagnoses)
* Can take notes on a patient and submit this to their profiles (prescribe patients, diagnose patients)
* Update medical history
* Are able to refer patients (can see list of all specialists available and then choose one to refer the patient to. (the patient then sees this and is able to schedule another appointment using the appointment scheduler.

**Provided APIs**
* Which doctors patients have "access" to

**Required APIs**
* Patient medical history


# Rough use case ideas for microservices
1. Log in (separate for doctors and patients???)
2. Patients view notifications
3. Doctor can refer patients
4. Patients can schedule appointments
5. Patients can modify or cancel upcoming appointments
6. Doctor can view and add to patients profiles (CRUD)

