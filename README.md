# Mustafa Abdulkader

**Computer Science · TH Köln, Campus Gummersbach**  
Open to working student roles in software development and AI engineering in Germany.

I build web apps and test how they behave at the edges. What happens when two bookings touch, or when a support ticket fits two teams equally well? I also co-founded [KI-Klub](https://ki-klub.pages.dev/), where students build small AI projects together.

[LinkedIn](https://www.linkedin.com/in/mustafa-abdulkader-ab9206176/) · [Live demo](https://mustidon.github.io/ticket-lens/)

## Projects you can try

### [Ticket Lens 2.1](https://github.com/mustidon/ticket-lens) · IT service desk

**React · TypeScript · Python · FastAPI · PostgreSQL · scikit-learn**

[Try the dashboard](https://mustidon.github.io/ticket-lens/) · [Explore the code](https://github.com/mustidon/ticket-lens) · [43 automated tests and Docker checks](https://github.com/mustidon/ticket-lens/actions/runs/52165701345)

[<img src="https://raw.githubusercontent.com/mustidon/ticket-lens/main/dashboard.jpg" width="680" alt="Ticket Lens dashboard showing incoming requests, team distribution and the ticket queue">](https://mustidon.github.io/ticket-lens/)

**When should a support tool ask a human?** Create a ticket with **“VPN und Drucker”**. Two teams score too close for an automatic assignment. Choose a team, resolve the ticket and see how the numbers change in **Analytics**.

The public demo runs in your browser with synthetic data. The [Docker version](https://github.com/mustidon/ticket-lens/blob/main/DEPLOY.md) adds a shared PostgreSQL queue, viewer and editor roles, and [checks for conflicting edits](https://github.com/mustidon/ticket-lens/blob/main/test_desk.py). I also compared [word and character matching](https://github.com/mustidon/ticket-lens#why-two-models) for German support requests.

### [Office Booking App](https://github.com/mustidon/office-booking-app) · Python, FastAPI, Vue

A room booked from 09:00 to 10:00 should be available at 10:00, but not at 09:59. I isolated this rule from the interface so it can be tested independently.

[Screenshots](https://github.com/mustidon/office-booking-app#readme) · [Booking logic](https://github.com/mustidon/office-booking-app/blob/main/backend/app/services/availability_service.py) · [Tests](https://github.com/mustidon/office-booking-app/blob/main/backend/tests/test_availability_service.py) · [Latest changes](https://github.com/mustidon/office-booking-app/commits/main/)

## University projects

| Project | My contribution |
| --- | --- |
| [CampusMensa](https://github.com/mustidon/mustidon/blob/main/projects/campusmensa.md) | Tested an AI coding workflow by deliberately breaking the exact-balance rule for a €4.50 meal. A regression test blocked the commit. |
| [ImmoFlow](https://github.com/mustidon/mustidon/blob/main/projects/immoflow.md) | Helped build a seven-module Spring Boot application with PostgreSQL and Flyway. Wrote tests for module boundaries and access rules. |
| [Fly brain simulation](https://github.com/mustidon/mustidon/blob/main/projects/fly-brain-simulation.md) | Built a 3D flight demo in Godot and C#. Verified a collision-free route through a virtual kitchen. |

**Languages** · Python, Java, Kotlin, C#, C, TypeScript, JavaScript, SQL
