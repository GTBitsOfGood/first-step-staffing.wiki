# Table of Contents
1. [Server Overview](#overview)
1. [Server Structure](#server)

## Server Overview<a name="overview"></a>
We are using Express with Mongoose to create our node server. 
We are using ES6 with Babel to compile the code. Babel automatically compiles at runtime.
Commands:
    - `npm run dev` this runs the nodemon dev server with runtime babel compilation
    - `npm run build` this builds the code for production using babel to compile
    - `npm start` this runs the code after building with the above command

## Server Structure <a name="server"></a>
Server is split into 3 subfolders
1. controllers
2. models
3. routes

These are all self-explanitory