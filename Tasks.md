# Product Vision Board
![image](https://github.com/EvelynZapata20/DoggyCare/assets/140737134/9fd80549-4229-4eb2-9fd2-05a36a172efc)

# Requirements Prioritisation - MoSCoW
## Must Have
|  ID  | Requirement |
| ---- | ------------- |
| FR01 | As soon as the dog owner logs in, the system shall provide the dog owner with the ability to visualize its dog's information (by selecting the tab related to the dog's information, the available tabs for the dog owner to choose from are account, dogs and appointments). |
| FR02 | After the user select a dog’s recommendation option, the system shall generate health recommendations by analyzing the dog's medical record, including past illnesses and treatments, offering general guidelines for optimal dog care. |
| FR03 | The system shall provide the vet with the ability to access to the medical record of each dog to manage the medical appointments that the dog had attended, the appointments fields will be date, type, symptoms, treatment, and recommendations.  |
| FR04 | During the dog registration process, the system shall verify the dog owner's registration status through the identification document. |
| FR05 | The system shall provide the vet with the ability to register the owner's pets, providing details such as photo, name, owner, birthdate, breed, gender and weight. |
| FR06 | The system shall provide the user with the ability to perform searches based on filters that contain the fields of each tab (date, appointment type, dog name, owner name, recommendations). |
| FR07 | The system shall provide the dog owner with the ability to see the information about all the registered clinics with a dashboard that includes their photo, address, ID, opening hours and rating. |
| FR10 | The system shall provide the vet with the ability to manage the dog’s vaccination card trough an option within the medical record, that will allow them to see the basic vaccination shots and mark which one has already been applied. |
| FR14 | The system shall provide the vet with the ability to edit dog’s information through an administration panel.  |

## Should Have
|  ID  | Requirement |
| ---- | ------------- |
| FR08 |  If the user doesn’t have an account, then the system should provide the user with the ability to register, including relevant personal data (Name, birthdate, identification, telephone, address, e-mail, password).  |
| FR09 | If the user already has an account, then the system should provide the user with the ability to log in using his e-mail and password. |
| FR11 | The system should provide the vet with the ability to schedule user appointments if and only if the appointment date is greater than the current date. |
| FR12 | After generating health recommendations about a dog's well-being, the system should display them in descending order of importance, starting with those that can have a great impact on the dog's health, and moving towards those of relatively minor importance. |
| FR13 | The system should provide the dog owner with the ability to see the information about the services offered by the veterinary clinics, like the available treatments. |
| FR15 | The system should provide the user with the ability to edit their personal info through an administration panel. |
| FR16 | If the dog owner can’t attend an appointment in the veterinary, the system should provide the dog owner with the ability to cancel a date that was programmed by the vet or themselves if and only if the current date is before the appointment’s date. |

## Could Have
|  ID  | Requirement |
| ---- | ------------- |
| FR17 | After accessing a vet service, the system could provide the dog owner with a form that allows them to submit reviews, and ratings for the services they have used.  |
| FR18 | The system could include a data export feature for vets that allows them to download information within the medical record including the vaccination card. |
| FR19 | If there are missing treatments, appointments or vaccines in the medical record of a dog, then the system could send notifications to the dog owner to remember them to complete those items. |
| FR20 | The system could provide the vet with the ability to post important information about their clinic in a news panel. |

## Won't Have
The system won’t have payment processing for veterinary services and treatments. 

# Domain Model

## Business rules:
* **Dog owner:** Name, birthdate, identification, telephone number, address, e-mail, password,clinic, rating.
* **Dog:** dog owner identification, name, ID, breed, birthdate, gender, weight, vaccines, image.
* **Medical Record:** Dog ID, symtoms, treatments, recommendations, date, appointment type.
* **Vet:** Name, age, identification, telephone number, e-mail, password, Specialty, experience, clinic, rating.
* **Appointments:** Time, date, dog owner name, vet name, clinic, type, id.
* **Treatment:** id, Name, Description, Duration, Price, Availability, clinic.
* **Clinic:** Name, Address, ID, Specialty, Opening hours, rating, photo.
* **Vaccination Card:** ID, dog_id, rabies, canine distemper, parvovirus, adenovirus, adenovirus2, parainfuenza, bordotela, lyme, canine influenza.
* **News:** ID, header, body, date, time, vet_id.

## Relations

* A user can have multiple dogs
* A user cannot NOT have identification, name, age, address, telephone, e-mail and password
* A dog cannot NOT have client identification, name, ID, breed, age, gender, vaccines, weight, image.
* A dog has many medical history.
* A vet may not have a specialty.
* The identification is unique for every user.
* The ID is unique for every dog.
* A user can be a vet or/and a client.
* A client can schedule appointments.
* A vet can schedule appointments
* A dog owner can rate clinics and vets
* A clinic has many dow owners, vets and treatmets.
* A vet can publish news.

## Diagram

![Imagen de WhatsApp 2023-09-10 a las 15 26 05](https://github.com/EvelynZapata20/DoggyCare/assets/103339379/12eac135-792f-4161-a0f4-fa88df55c146)


# High-Level Design

![High-Level Desing](https://github.com/EvelynZapata20/DoggyCare/assets/140737134/47a35755-e79e-4338-bbd9-294858a41175)


# Component Diagram
![Diagrama de componentes ](https://github.com/EvelynZapata20/DoggyCare/assets/54869521/0661b209-2cb7-47ee-9073-aa3f76c2eff0)

# Deployement Diagram
![Imagen de WhatsApp 2023-09-10 a las 18 36 59](https://github.com/EvelynZapata20/DoggyCare/assets/103339379/6a3421cf-6c90-4eb2-856a-8a3b5ef549ec)



