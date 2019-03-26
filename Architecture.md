# Table of Contents
1. [File Structure](#filestructure)
    - [Client](#client)
         - [src](#src)
    - [Server](#server)
2. [Database structure](#dbstructure)
3. [Assumptions and Defaults](#assumpt)
4. [Future plans](#future)

We are using a MERN Stack.

---
## File Structure <a name="filestructure"></a>
Our project is split into 2 subdirectories
  - Client
  - Server

### Client Structure <a name="client"></a>
Client is split into
  - public:
  contains static assets e.g. stylesheets, images, fonts, etc.
  - src:
  React application

#### src structure <a name="src"></a>
- actions:
Redux actions
- components:
reusable components
- constants:
Redux types
- pages:
React pages/containers utilizing components
- reducers:
Redux reducers
- store:
Redux store

### Server Structure <a name="server"></a>
Server is split into 3 subfolders
1. controllers
2. models
3. routes

These are all self-explanitory

## Database Structure <a name="dbstructure"></a>
Our Mongo database is structured as follows:
* location
    - streetNumber: number, required
    - StreetName: string, required
    - city: string, required
    - state: string, required
* user
    - firstName: string, required
    - lastName: string, required
    - ssn: 9 digit number, required
    - birthday: date, required
* equipment
    - name: string
    - cost: number
* job
    - name: string, required
    - location: reference to location model, required
    - peopleNeeded: number, required
    - transportationType: enum ['Van', 'Uber'], required,
    - transportationCost: number, required

## Assumptions and defaults <a name="assumpt"></a>
_These will likely change based off of future plans_
* Currently location defaults to the Atlanta location

## Future Plans <a name="future"></a>
* location will need to be expanded, FSS would like to use the web app in other locations as well. Users should likely be associated with a location