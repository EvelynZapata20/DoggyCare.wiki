# Product Vision Board
![image](https://github.com/EvelynZapata20/DoggyCare/assets/140737134/9fd80549-4229-4eb2-9fd2-05a36a172efc)

# Requirements Prioritisation - MoSCoW
## Must Have
|  ID  | Requirement |
| ---- | ------------- |
| FR01 | As soon as the user logs in, the system shall provide the user with the ability to choose the tab related to their pet's information that they want to see, the available tabs for the user to choose from are pet profile, health predictions or specific appointments.   |
| FR02 | After selecting a dog, the system shall be able to offer health recommendations by analyzing the pet's medical history, including past illnesses and treatments, offering general guidelines for optimal dog care. |
| FR03 | During the pet registration process, the system shall enable the veterinary clinic staff to verify the owner's registration status within the system through a list of the registered owners.  |
| FR04 | The system shall provide the vets with the ability to register the client's pets, providing details such as name, photo, breed, birthdate, gender, medical history, vaccines and extra info.   |
| FR05 | The system shall provide the clients with the ability to perform searches based on their dog’s breed, birthdate, and medical history to obtain a list of possible associated diseases or common health issues.  |
| FR06 | The website shall be able to show all information about the veterinary to the user like the address phone number, and all the basic information.  |

## Should Have
|  ID  | Requirement |
| ---- | ------------- |
| FR07 | if the user doesn’t have an account, then the system should provide the users with the ability to register, including relevant personal data (Name, birthdate, identification, telephone, cellphone, address, e-mail, user type, password and extra personal info). |
| FR08 |  If the user already has an account, then the system should provide the user with the ability to log in using his e-mail and password.  |
| FR09 | The system should provide the clinics with the ability to schedule user appointments if and only if the appointment date is greater than the current date.  |
| FR10 | After generating health recommendations about a dog's well-being, the system should display them in descending order of importance, starting with those that can have a great impact on the dog's health, and moving towards those of relatively minor importance. |
| FR11 | After reading the dog’s information, the system should provide detailed information about the services offered by the veterinary clinics (the available treatments).  |
| FR12 | The system should provide the veterinary clinics with the ability to access an administration panel where they can manage their client and pet information. |
| FR13 | The system should provide the users with the ability to access an administration panel where they can manage their personal info. |
| FR14 | The website should provide the user with the ability to communicate with the veterinary, the veterinary would select the opening hours they respond to this chat.  |
| FR15 | If the user can’t attend an appointment in the veterinary, the website should provide the user with the ability to cancel a date that was programmed by the veterinary or the user. |

## Could Have
|  ID  | Requirement |
| ---- | ------------- |
| FR16 | After accessing a veterinary clinic or service, the system could provide the user with an interactive form that allows them to submit reviews, feedback, and ratings for the veterinary clinics and services they have used, as well as rate the professionals who provided the service.   |
| FR17 | The system could include a data export feature for clinics that allows them to generate and download comprehensive reports on their patients' health trends, including relevant and detailed information like medical history, medication records, immunizations, and treatment progress.   |
| FR18 |  If the client's pet has the possibility of suffering from a disease, the system could send a notification to the principal DoggyCare page reminding the client about preventive care for his pet.  |
| FR19 | The service could provide a space for the veterinary where they can post important information for the users. |
| FR20 | The service could provide the user with the ability to take a virtual appointment for his pet in the veterinary, the user can take one virtual appointment only if the veterinary provides this type of service.  |
| FR21 | The service could be able to show the different types of appointments the user can select for his pet. |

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



