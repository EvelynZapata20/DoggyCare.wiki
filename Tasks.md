# Product Vision Board
![image](https://github.com/EvelynZapata20/DoggyCare/assets/140737134/9fd80549-4229-4eb2-9fd2-05a36a172efc)

# Requirements Prioritisation - MoSCoW
## Must Have
|  ID  | Requirement |
| ---- | ------------- |
| FR01 | As soon as the dog owner logs in, the system shall provide them with the ability to choose the tab related to their dog's information that they want to see, the available tabs for the dog owner to choose from are account, dogs and appointments. |
| FR02 | After the user select a dog’s recommendation option, the system shall generate health recommendations by analyzing the dog's medical record, including past illnesses and treatments, offering general guidelines for optimal dog care. |
| FR03 | The system shall provide the vet with the ability to access to the medical record of each dog to manage the medical appointments that the dog had attended, the appointments fields will be date, type, symptoms, treatment, and recommendations.  |
| FR04 | During the dog registration process, the system shall verify the dog owner's registration status through the identification document. |
| FR05 | The system shall provide the vet with the ability to register the owner's pets, providing details such as photo, name, owner, birthdate, breed, gender and weight. |
| FR06 | The system shall provide the user with the ability to perform searches based on filters that contain the fields of each tab. |
| FR07 | 7.	The system shall provide the dog owner with the ability to see the information about all the registered clinics with a dashboard that includes their photo, address, ID, opening hours and rating. |

## Should Have
|  ID  | Requirement |
| ---- | ------------- |

| FR08 |  If the user doesn’t have an account, then the system should provide the user with the ability to register, including relevant personal data (Name, birthdate, identification, telephone, address, e-mail, password).  |
| FR09 | If the user already has an account, then the system should provide the user with the ability to log in using his e-mail and password. |
| FR10 | The system should provide the vet with the ability to manage the dog’s vaccination card trough an option within the medical record, that will allow them to see the basic vaccination shots and mark which one has already been applied. |
| FR11 | The system should provide the vet with the ability to schedule user appointments if and only if the appointment date is greater than the current date. |
| FR12 | After generating health recommendations about a dog's well-being, the system should display them in descending order of importance, starting with those that can have a great impact on the dog's health, and moving towards those of relatively minor importance. |
| FR13 | The system should provide the dog owner with the ability to see the information about the services offered by the veterinary clinics, like the available treatments. |
| FR14 | The system should provide the vet with the ability to access an administration panel where they can edit their dog’s information.  |
| FR15 | The system should provide the user with the ability to access an administration panel where they can edit their personal info. |
| FR16 | 16.	If the dog owner can’t attend an appointment in the veterinary, the system should provide the dog owner with the ability to cancel a date that was programmed by the vet or themselves if and only if the current date is before the appointment’s date. |

## Could Have
|  ID  | Requirement |
| ---- | ------------- |
| FR17 | After accessing a vet service, the system could provide the dog owner with a form that allows them to submit reviews, feedback, and ratings for the services they have used.  |
| FR18 | The system could include a data export feature for vets that allows them to download information within the medical record including the vaccination card. |
| FR19 | If there are missing treatments, appointments or vaccines in the medical record of a dog, then the system could send notifications to the dog owner to remember them to complete those items. |
| FR20 | The system could provide the vet with the ability to post important information about their clinic in a news panel. |

## Won't Have
The system won’t have payment processing for veterinary services and treatments. 

# Domain Model

## Business rules:
* **User:** Name, age, identification, telephone number, cell phone number, address, e-mail, password
* **Client:** Number of dogs, history.
* **Dog:** client identification, name, ID, breed, age, gender, weight, medical history, vaccines, extra info.
* **Medical History:** Dog ID, diseases, treatments, appointments, medical tests.
* **Vet:** Specialty, experience, clinics.
* **Appointments:** Time, date, client name, dog name, vet name, place, type.
* **Diseases:** Name, Risk, Symptom, frequency, Description, Treatment.
* **Treatment:** Name, Description, Duration, Price, Availability.
* **Clinic:** Name, Address, ID, Specialty, Opening hours, valoration.

## Relations

* A user can have multiple dogs
* A user can have multiple cellphone numbers
* A user may not have a telephone number
* A user cannot NOT have identification, name, age, address, e-mail and password
* A dog cannot NOT have client identification, name, ID, breed, age, gender, medical history, vaccines, weight.
* A dog has a unique client.
* A dog has a unique medical history.
* We need to know the age of a player
* A vet may not have a specialty.
* The identification is unique for every user.
* The ID is unique for every dog.
* The time and date are unique for every appointment.
* A user can be a vet or/and a client.
* A client can schedule appointments.
* A vet can schedule appointments
* A pet can have one or more Treatments

## Diagram

![image](https://github.com/EvelynZapata20/DoggyCare/assets/140737134/89d7fbbc-63ed-4605-b7ec-65f720f4f9a3)


# High-Level Design

![High-Level Desing](https://github.com/EvelynZapata20/DoggyCare/assets/140737134/47a35755-e79e-4338-bbd9-294858a41175)


# Component Diagram
![Diagrama de componentes ](https://github.com/EvelynZapata20/DoggyCare/assets/54869521/0661b209-2cb7-47ee-9073-aa3f76c2eff0)

# Deployement Diagram
![Deployement Diagram](https://github.com/EvelynZapata20/DoggyCare/assets/103339379/3530dbed-0fb0-45c8-b9bf-bc048e279281)



