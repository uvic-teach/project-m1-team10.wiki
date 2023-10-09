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
* Which doctors patients have "access" to

**Required APIs**
* Patient medical history


# Rough use case ideas for microservices
1. Log in (separate for doctors and patients???) [profile]
2. Patients view notifications [profile]
3. Doctor can refer patients [doctors perspective]
4. Patients can schedule appointments [appointments]
5. Patients can modify or cancel upcoming appointments [appointments]
6. Doctor can view and add to patients profiles (CRUD) [doctor perspective]

