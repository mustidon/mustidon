# Mustafa Abdulkader

**Computer Science · TH Köln, Campus Gummersbach**  
Open to working student roles in software development and AI engineering in Germany.

I build web apps and test how they behave at the edges. What happens when two bookings touch, or when a support ticket fits two teams equally well? I also co-founded [KI-Klub](https://ki-klub.pages.dev/), where students build small AI projects together.

[LinkedIn](https://www.linkedin.com/in/mustafa-abdulkader-ab9206176/) · [Live demo](https://mustidon.github.io/ticket-lens/)

## Projects you can try

### [Ticket Lens](https://github.com/mustidon/ticket-lens) · Python, FastAPI, JavaScript, SQLite

Try **“VPN und Drucker”** in the [live demo](https://mustidon.github.io/ticket-lens/). The browser classifier asks for clarification when two teams score too close together. The optional Python API also checks word fragments to recognize German compounds like “Druckerproblem”. In the [local Docker demo](https://github.com/mustidon/ticket-lens#review-a-prediction-locally), a reviewer can assign the ticket to a team. SQLite keeps the decision without storing the ticket text.

[Python API](https://github.com/mustidon/ticket-lens/blob/main/api.py) · [Model comparison](https://github.com/mustidon/ticket-lens#why-two-models) · [Tests & Docker persistence check](https://github.com/mustidon/ticket-lens/actions/workflows/tests.yml) · [Latest changes](https://github.com/mustidon/ticket-lens/commits/main/)

### [Office Booking App](https://github.com/mustidon/office-booking-app) · Python, FastAPI, Vue

A room booked from 09:00 to 10:00 should be available at 10:00, but not at 09:59. I isolated this rule from the interface so it can be tested independently.

[Screenshots](https://github.com/mustidon/office-booking-app#readme) · [Booking logic](https://github.com/mustidon/office-booking-app/blob/main/backend/app/services/availability_service.py) · [Tests](https://github.com/mustidon/office-booking-app/blob/main/backend/tests/test_availability_service.py) · [Latest changes](https://github.com/mustidon/office-booking-app/commits/main/)

## University projects

| Project | My contribution |
| --- | --- |
| [CampusMensa](https://github.com/mustidon/mustidon/blob/main/projects/campusmensa.md) | Tested an AI coding workflow by deliberately breaking the exact-balance rule for a €4.50 meal. A regression test blocked the commit. |
| [ImmoFlow](https://github.com/mustidon/mustidon/blob/main/projects/immoflow.md) | Helped build a seven-module Spring Boot application with PostgreSQL and Flyway. Wrote tests for module boundaries and access rules. |
| [Fly brain simulation](https://github.com/mustidon/mustidon/blob/main/projects/fly-brain-simulation.md) | Built a 3D flight demo in Godot and C#. Verified a collision-free route through a virtual kitchen. |

**Languages** · Python, Java, Kotlin, C#, C, JavaScript, SQL
