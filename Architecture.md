# Table of Contents
1. [Database structure](#dbstructure)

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