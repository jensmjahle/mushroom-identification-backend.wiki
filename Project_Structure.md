# 📁 Project Structure

## Backend
```
src/
├── main/java/ntnu/idi/mushroomidentificationbackend/
│   ├── config/
│   ├── controller/
│   ├── dto/
│   ├── exception/
│   ├── handler/
│   ├── listener/
│   ├── mapper/
│   ├── model/
│   ├── repository/
│   ├── security/
│   ├── service/
│   ├── task/
│   ├── util/
└── resources/
    ├── application.properties
    ├── static/
upload/
├── <requestId>/
│ └── <mushroomId>/
│ ├── <imageId1>.jpg
│ └── <imageId2>.jpg
```


- **main/java/ntnu/idi/mushroomidentificationbackend/**:  
  Contains all Java source packages, organised by responsibility:
  - **config/**: Application and framework configuration classes  
  - **controller/**: REST controllers and endpoint definitions  
  - **dto/**: Data Transfer Objects for requests and responses  
  - **exception/**: Custom exception types  
  - **handler/**: Exception handlers and advice classes  
  - **listener/**: Application event listeners  
  - **mapper/**: Conversion logic between entities and DTOs  
  - **model/**: JPA entities and domain classes  
  - **repository/**: Spring Data JPA repositories  
  - **security/**: Security configuration and utilities  
  - **service/**: Business logic and service implementations  
  - **task/**: Scheduled tasks (e.g., statistics logging)  
  - **util/**: General-purpose helpers and utilities  

- **resources/**:  
  - **application.properties**: Externalised configuration  
  - **static/**: Static assets served by Spring Boot (e.g., images)  

- **upload/**: Filesystem directory where user‐uploaded mushroom images are stored  
  - **\<requestId\>/**: Folder for each anonymous user request  
  - **\<mushroomId\>/**: Subfolder per mushroom entity within the request  
  - **\<imageId\>.jpg**: Individual image files uploaded by the user  
---

## Frontend
```
public/
├── assets/
├── content/
└── themes/
src/
├── assets/
├── components/
├── composables/
├── config/
├── layouts/
├── locales/
├── router/
├── service/
├── store/
├── utils/
├── views/
```


- **public/**: Static files served directly by the web server  
  - **assets/**: Images, fonts and other media  
  - **content/**: Markdown or JSON files for dynamic pages  
  - **themes/**: CSS, variables and theme configurations  

- **src/**: Vue (or similar) application code  
  - **assets/**: Bundled images and styles  
  - **components/**: Reusable UI components  
  - **composables/**: Composition‐API hooks and logic  
  - **config/**: Environment and feature flag settings  
  - **layouts/**: Application layout components  
  - **locales/**: Translation files  
  - **router/**: Route definitions  
  - **service/**: API clients and data services  
  - **store/**: State management (Vuex/Pinia)  
  - **utils/**: Utility functions and helpers  
  - **views/**: Page‐level components  
