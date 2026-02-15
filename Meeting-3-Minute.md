# Meeting 3
- 📆 11nd February 2026
- ⏰ 12:45 - 13:00  and 16:40 - 17:30 (in class + online)

## 🗣️ Participants
- Adriana García Suárez 
- David Cabo Stroup
- Ana Pérez Bango
- Luisa Natalia Rodriguez Torres

## 🧾 Discussions and decision taken 
We've decided that for next week's first delivery, we want a web-based prototype of the game. Thanks to Ana's work, we already know how to deploy the project on a virtual machine, and the documentation, which is our other objective, is almost complete. To finish the documentation, Luis just needs to complete section 04. We've discussed that to have a minimum prototype, we need to:

- Connect the Rust logic to the React interface.

- Design and implement these interfaces in React.

- Design and connect a minimal database to remember the user. 

After discussing it, we've concluded that a good way to distribute the workload would be for one person to continue with the gateway, another with the database, and two with the interface, since it's the most time-consuming part, combining wireframe design with designing using React.

Regarding development, Ana started implementing a Gateway a few days ago and will be in charge of developing the dashboard on the website, She may also modify aspects of the gamey engine if required

Adriana  has taken on the responsibility of researching how to create a new database in MongoDB and connect it to the project, this process will lead her to modify the userservice. She will also start a new page on the wiki to keep track of the project's architectural decisions in a clear and organized way.

Luisa needs to finish correcting the remaining documentation and is studying React for implementation.

And finally, David will be working jointly with Luisa.

***

## Open issues
- **[#2](/Arquisoft/yovi_en2c/issues/2)** : First documentation draft (Ana, Adriana, Luisa and David)
> Objective : develop a first version of the documentation of the code among all the developers of the proyect
> only section 04 needs to be corrected to close the issue
- **[#5](/Arquisoft/yovi_en2c/issues/5)** : Gateway initial implementation (Ana)
> Objective :  create a secure and efficient API gateway that seamlessly connects a Rust-based backend logic layer with a React frontend client.


## New issues
- **[#12](/Arquisoft/yovi_en2c/issues/12)** : Design and integrate initial DBfor user persistence (Adriana)
>  Objectives : design database structure, create connection with MongoDB and intregate DB with current proyect logic
- **[#13](/Arquisoft/yovi_en2c/issues/13)** : Add Architecture Decision Record (ADR) to wiki 
> Objectives : Create new page in wiki to keep track of ADR and record the current decisions

***

## ✏️ Meeting Writer
- Adriana Garcia Suarez