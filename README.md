# System-Analysis-and-Design-documentation


* Briefly summarize the DriverPass project. Who was the client? What type of system did they want you to design?

The client was DriverPass, a company looking to prepare students for DMV driving tests through online classes, practice exams, and in-person driving lessons. They wanted a cloud-based system that'd allow students to purchase training packages, manage appointments, and track their progress. The system also needed to support business operations, including managing employees, instructors, vehicles, and customer information, while keeping training materials current with DMV requirements.

* What did you do particularly well?

I think I did well at identifying the client's requirements and considering situations that could cause problems during operation. As an example, I designed the appointment scheduling process to prevent students from booking more driving hours than their package allows, and prevents multiple students from reserving the same instructor or vehicle at the same time. I also considered the system's adaptability by designing it to scale with more instructors and vehicles as they grow. I also made an effort to maintain consistency between my business requirements and UML diagrams.
  
* If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?

My class diagram could be revised to improve its readability. It represents the major components of the systems, but the number of classes, attributes, and relationships can make it difficult to follow. I think grouping related classes and reducing unnecessary complexity could be accomplished while preserving the relationships needed to meet the client's requirements. 
  
* How did you interpret the user’s needs and implement them into your system design? Why is it so important to consider the user’s needs when designing?

I reviewed the interview transcript and identified the needs of each type of user before turning those into functional and nonfunctional requirements. For example, students need a convenient way to schedule driving lessons, so I designed a calendar-based scheduling process that I've experienced in similar systems. The owner wanted accountability for reservation changes, so I incorporated activity tracking as well. The IT officer needs control over employee access, which I also addressed through account management and user permissions.

It's important to understand how people will interact with the system, it helps improve the usability and avoid unnecessary features, plus it reduces the amount of work needed to make change later in development.
  
* How do you approach designing software? What techniques or strategies would you use in the future to analyze and design a system?

My initial approach is to try to understand the problem and what the software is intended to solve, then I can identify the users and their needs and establish clear requirements before beginning development. I can further break this down by utilizing process and object modeling, which help provide different perspectives of the same system. Then activity and sequence diagrams can help understand how processes and interactions should actually work. And the class diagrams help me identify how information relates and how it should be organized.

In future projects, I will continue doing an iterative design process. With early prototypes, you can let users interact with features and guide it before significant development takes place. It helps identify issues, improve usability, and ensure the software meets the client's needs.
