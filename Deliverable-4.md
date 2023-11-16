# 1. Project requirements
|  Requirement Identifier  | Requirement | Developed (Yes/No)  |
| ------------------------ | ----------- | --------------------- |
| FR01 | As soon as the dog owner logs in, the system shall provide the dog owner with the ability to visualize its dog's information (by selecting the tab related to the dog's information, the available tabs for the dog owner to choose from are account, dogs and appointments). | Yes |
| FR02 | After the user select a dog’s recommendation option, the system shall generate health recommendations by analyzing the dog's medical record, offering general guidelines for optimal dog care. | Yes |
| FR03 | The system shall provide the vet with the ability to access to the medical record of each dog to manage the medical appointments that the dog had attended, the appointments fields will be date, type, symptoms, treatment, and recommendations. | Yes |
| FR04 | During the dog registration process, the system shall verify the dog owner's registration status through the name. | Yes |
| FR05 | The system shall provide the vet with the ability to register the owner's pets, providing details such as photo, name, owner, birthdate, breed, gender and weight. | Yes |
| FR06 | The system shall provide the user with the ability to perform searches based on filters that contain the fields of each tab (date, appointment type, dog name, owner name, recommendations). | Yes |
| FR07 | The system shall provide the dog owner with the ability to see the information about all the registered clinics with a dashboard that includes their photo, address, ID, opening hours and rating. | Yes |
| FR08 |  If the user doesn’t have an account, then the system should provide the user with the ability to register, including relevant personal data (name, birthdate, identification, telephone, address, e-mail, password).  | Yes |
| FR09 | If the user already has an account, then the system should provide the user with the ability to log in using his username and password. | Yes |
| FR10 | The system shall provide the vet with the ability to manage the dog’s vaccination card trough an option within the medical record, that will allow them to see the basic vaccination shots and mark which one has already been applied. | Yes |
| FR11 | The system should provide the vet with the ability to schedule user appointments if and only if the appointment date is greater than the current date. | Yes |
| FR12 | After generating health recommendations about a dog's well-being, the system should display them in descending order of importance, starting with those that can have a great impact on the dog's health, and moving towards those of relatively minor importance. | Yes |
| FR13 | The system should provide the dog owner with the ability to see the information about the services offered by the veterinary clinics, like the available treatments. | Yes |
| FR14 | The system shall provide the vet with the ability to edit dog’s information through an administration panel.  | Yes |
| FR15 | The system should provide the user with the ability to edit their personal info through an administration panel. | Yes |
| FR16 | If the dog owner can’t attend an appointment in the veterinary, the system should provide the vet with the ability to cancel a date that was programmed if and only if the current date is before the appointment’s date. | Yes |
| FR17 | After accessing a vet service, the system could provide the dog owner with the ability to submit ratings for the services they have used trough a form.  | Yes |
| FR18 | The system could include a data export feature for vets that allows them to download information within the medical record including the vaccination card. | No |
| FR19 | If there are missing treatments, appointments or vaccines in the medical record of a dog, then the system could send notifications to the dog owner to remember them to complete those items. | Yes |
| FR20 | The system could provide the vet with the ability to post important information about their clinic in a news panel. | Yes |
| FR21 | The system should provide admin vets with the ability to see and manage the information about their veterinary clinic and the available treatments. | Yes |
| FR22 | The system should provide vets with the ability to see the data collection about the type of appointments the pet owners most request to the veterinary, for the vet can analyze this information.	 | Yes |

# 2. Poster
![image](https://github.com/EvelynZapata20/DoggyCare/assets/103339379/69fff843-8003-4c45-b3f3-6131179a81b9)

# 3. System design
## 3.1. Data Model
### 3.1.1. Relational Database Model (RDS)
![Imagen de WhatsApp 2023-11-12 a las 18 14 05_ca314d12](https://github.com/EvelynZapata20/DoggyCare/assets/103339379/7243169d-51af-417c-a251-b0dc595ef905)

### 3.1.2. Data Dictionary
![Imagen de WhatsApp 2023-11-12 a las 18 14 03_f83d27f1](https://github.com/EvelynZapata20/DoggyCare/assets/103339379/a33e2e48-a8e1-48fa-8852-ba0b5dc76715)     
![Imagen de WhatsApp 2023-11-12 a las 18 14 03_18974e6b](https://github.com/EvelynZapata20/DoggyCare/assets/103339379/f602a0a8-0dda-4ad2-80b5-6d0b358b3840)     
![Imagen de WhatsApp 2023-11-12 a las 18 14 03_903f3e97](https://github.com/EvelynZapata20/DoggyCare/assets/103339379/730f3b07-17f9-43d4-93c3-c66cae4e8ec7)     
![Imagen de WhatsApp 2023-11-12 a las 18 14 04_fb3494f4](https://github.com/EvelynZapata20/DoggyCare/assets/103339379/8a5dbb5e-f549-4c5e-bd78-df9d689840ea)     
![Imagen de WhatsApp 2023-11-12 a las 18 14 04_06ce3fc1](https://github.com/EvelynZapata20/DoggyCare/assets/103339379/cb0294ce-7a59-4dae-b853-ef8ec5a93ac2)     
![Imagen de WhatsApp 2023-11-12 a las 18 14 04_bdf23b19](https://github.com/EvelynZapata20/DoggyCare/assets/103339379/6223bce1-3871-457c-bd6d-5fdacf1f1828)     
![Imagen de WhatsApp 2023-11-12 a las 18 14 04_0d6a0403](https://github.com/EvelynZapata20/DoggyCare/assets/103339379/d36ea975-3bfd-40d1-a407-ab19c3f56117)     
![Imagen de WhatsApp 2023-11-12 a las 18 14 04_d4f90c76](https://github.com/EvelynZapata20/DoggyCare/assets/103339379/640afebe-8790-4f46-9214-da8362a9a060)     
![Imagen de WhatsApp 2023-11-12 a las 18 14 04_e0a70993](https://github.com/EvelynZapata20/DoggyCare/assets/103339379/c0fa639b-214e-484c-9ab0-733c0d68f018)     
![Imagen de WhatsApp 2023-11-12 a las 18 14 05_eb1639a2](https://github.com/EvelynZapata20/DoggyCare/assets/103339379/2469f025-cbfb-4098-a597-5c2534c08753)     
![Imagen de WhatsApp 2023-11-12 a las 18 14 05_33ea5837](https://github.com/EvelynZapata20/DoggyCare/assets/103339379/3048fc33-c7f8-4414-b8aa-7ecc89508fc3)     
![Imagen de WhatsApp 2023-11-12 a las 18 14 05_a08ebc38](https://github.com/EvelynZapata20/DoggyCare/assets/103339379/b8f74a9a-5a70-4724-886b-8b51c1b3ad85)     
![Imagen de WhatsApp 2023-11-12 a las 18 14 05_934b015c](https://github.com/EvelynZapata20/DoggyCare/assets/103339379/af162302-5171-454d-9007-9a08b1da6f86)

## 3.2. Implementation View
![image](https://github.com/EvelynZapata20/DoggyCare/assets/54869521/1382b744-5b1b-4da7-a367-2c90c2f1907b)
## 3.3. Deployment View
![image](https://github.com/EvelynZapata20/DoggyCare/assets/103339379/a119f2d4-009d-4c07-9a82-0d99d47d4f04)

# 4. Usability analysis
|  Comment / Observation  | Possible Improvement Action | Improvement Implementation (Yes/No)  |
| ------------------------ | ----------- | --------------------- |
| "It's a bit disappointing that the webpage only functions properly on a computer and doesn't have good functionality on a cellphone" | Implement a responsive design to adapt to different devices, especially mobile phones and tablets.  | No (There are some tabs that are not fully responsive)|
| "There should be more security when a veterinarian registers as a member of a clinic" | Implement a clinic authentication system where verification is required during registration, distinguishing between regular veterinarians and administrators | No |
| "Although the page has general acceptance in terms of its functionalities, I would like it to be possible to have more direct contact with the veterinarian my pet goes to." | Implement a chat system so veterinarians can communicate in real time with pet owners.  | No |
| "I really like the application and I think it would be even better if a way to make recommendations through artificial intelligence could be implemented to have more complete analysis." | Implement a model which is trained with information that makes recommendations based on the pet's medical history.  | No |

# 5. Repository
https://github.com/EvelynZapata20/DoggyCare.git

# 6. Video
https://youtu.be/TH4QQZEQ5GE 

# 7. Project Management
## 7.1. Backlog
[Backlog](https://github.com/users/EvelynZapata20/projects/1/views/1)
## 7.2. Weekly Meetings
[Weekly](https://github.com/EvelynZapata20/DoggyCare/wiki/Weekly)
## 7.3. Retrospective
[Sprint Retrospectives - Sprint 4](https://github.com/EvelynZapata20/DoggyCare/wiki/Sprint-Retrospectives#sprint-4)