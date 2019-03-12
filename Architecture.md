We are using a MERN Stack.
---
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