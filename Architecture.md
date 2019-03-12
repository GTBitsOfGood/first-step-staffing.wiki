# Table of Contents
1. [Database structure](#dbstructure)
2. [Assumptions and Defaults](#assumpt)
3. [Future plans](#future)

We are using a MERN Stack.

---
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
* location will need to be expanded, FFS would like to use the web app in other locations as well. Users should likely be associated with a location