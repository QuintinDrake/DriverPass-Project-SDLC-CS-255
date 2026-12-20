DriverPass | CS 255 Systems Analysis and Design
Quintin Drake · Southern New Hampshire University
Project overview
My client, DriverPass, wanted to help students prepare for their DMV exams and get experience behind the wheel. I designed a web-based system where students could access online lessons, take practice tests, and schedule driving lessons based on their training package. Staff also needed a way to manage reservations for students who called or came into the office.
- [Project One — Business Requirements](DriverPass_Business_Requirements.docx)
- [Project Two — System Design](DriverPass_System_Design.docx)
What I did well
I think my strongest work was breaking down what happens when a student books a two-hour driving lesson. An open time on a calendar only tells part of the story. The student needs enough hours left in their package, and both a trainer and a car have to be available. My UML sequence diagram shows when the system checks those conditions and records who made the reservation. I also made sure the student receives confirmation only after the system saves the lesson and its activity record.
What I would revise
I would add a second scenario to the booking sequence diagram showing what happens when a student and a secretary try to reserve the same time slot. I would show the system checking availability again as it saves each request. The person who misses the slot should see other available times without having to reenter the student's information. That would give developers a specific situation to test and make the process less frustrating for users.
How user needs shaped my design
I reviewed the client interview and considered how each person would use the system. For example, a student booking online and a secretary taking a phone call need access to the same schedule. I designed both booking methods around a shared calendar so staff could see reservations students made online. I also accounted for students who might need to stop halfway through a practice test by including options to save and resume their work. Considering how people actually use the system helped me identify requirements I could have missed if I had focused only on the features the client listed.
How I approach software design
I start by asking users to walk me through a typical task and explain where they run into problems. I use a use case diagram to identify who can do what, then use activity and sequence diagrams to work through the steps. A class diagram helps me decide what information the system needs to keep and how those records relate to each other.

In future projects, I would review a simple prototype with users before finalizing the design. For DriverPass, I would ask a student and a secretary to reschedule a lesson and watch where each person hesitates. I would use their feedback to revise the workflow and write acceptance tests for the situations they encountered.
