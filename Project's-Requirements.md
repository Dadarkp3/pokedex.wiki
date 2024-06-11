# Application Requirements


## Functional Requirements

### 1. Search Functionality
* Users must be able to search for Pokémon by name.
* The search should be initiated by pressing the ENTER key.
* No action should occur if the input field is empty or if the input value is the same as the previous search.
* The input field should be disabled during the search to prevent multiple requests.

### 2. Input Control
* The input field must be controlled to handle user interactions correctly.

### 3. Display States
#### 3.1 Loading State
_**Provide user feedback during the search (e.g., a loading indicator).**_

<img src="https://github.com/Dadarkp3/pokedex/assets/11527425/4f047639-2c23-42d7-afdd-afe079c6f689" alt="loading_state" width="200px"/>

#### 3.2 Initial/Empty State
**_Display a message indicating the user can search when the application starts or when no Pokémon are displayed._**

<img src="https://github.com/Dadarkp3/pokedex/assets/11527425/cf46d307-f49d-4508-be72-e12eb8195b8c" alt="initial_state" width="200px"/>

#### 3.3 Not Found State
**_Display a message indicating no results were found if the search returns no data._**

<img src="https://github.com/Dadarkp3/pokedex/assets/11527425/3ae8f255-9ce1-4b55-9e47-a64591a20001" alt="not_found_state" width="200px"/>

#### 3.4 Found State
**_Display the Pokémon if found._**

<img src="https://github.com/Dadarkp3/pokedex/assets/11527425/c38e302b-874f-48fc-be15-b20d8eea8ca8" alt="found_state" width="200px"/>

### 4. Backend for Frontend (BFF) Communication
* The application must communicate with a BFF that interacts with the PokeAPI.
* The BFF must cache results to ensure service stability, even if the PokeAPI is unstable or down, and to conserve resources.

## Non-Functional Requirements


### 1. Technology Stack
* The frontend application must be written in React.
* The choice of using frameworks (e.g., Next.js, Gatsby) is optional.

### 2. Repository and Documentation
* Share one or more repositories with the code.
* Include a README file with instructions on how to run the applications locally.

### 3. Optional Use of UI Component Libraries
* The use of UI Component Libraries is optional.

### 4. Local Deployment
* The applications do not need to be deployed online; they must be runnable locally.

_These requirements outline the essential functionalities and considerations for the development and deployment of the Pokémon search application._