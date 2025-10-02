# Needs Brief – USIU First-Year Companion

## Audience & Context
The microsite is intended for new USIU students during Orientation Week. It provides a friendly welcome and simple tools to help them estimate weekly living costs and adjust to campus life. Because the target audience is young students, the site must be mobile-friendly, accessible, and easy to use.

## Core Jobs to be Done (MVP)
1. **Personalized Greeting**  
   - On load, prompt the user for their first name.  
   - Display a personalized greeting on the page.  
   - Log the name to the console for debugging.  

2. **Campus Cost/Commute Estimator**  
   - Input values (via prompt):  
     - Days on campus  
     - Cost per trip (KSh)  
     - Snacks per day and price  
   - Output weekly totals:  
     - Transport costs  
     - Snack budget  
     - Overall weekly estimate  
     - Suggested 10% savings.  
   - Results displayed in a clear summary section on the page and logged to console.

3. **Theme Toggle**  
   - Allow students to switch between day/night mode using a button.  
   - Theme changes background and text colors.

## Constraints
- No external libraries, frameworks, or network calls.  
- Built only with **vanilla HTML5, CSS, and introductory JavaScript**.  
- Must run instantly in browser and inside a Docker container.  

## Success Criteria
- Loads quickly.  
- Prompts once on load.  
- Calculates correctly.  
- Shows a neat summary.  
- Runs with `docker run -p 8080:80`.  
- Clean, accessible HTML and CSS.  
- Clear console logs for debugging.
