## Search input section

Ways of thinking about forms in React:
- bypass components' state completely and get your input field directly to the DOM (typical way)
- React - is made to manage state, so let's pit the ```form``` state inside of our component

### To build search input section to filter our contact list:
- connect the ```input``` field to whatever the value of a certain property on put state is
- update the UI based on that form data (which we did bind with the property on our state) 

### Rule: 
**If:** you want form data to update the UI (besides updating the actual input field itself)

**Then:** make your form Controlled component

**Otherwise:** just stick the form data in the DOM to grab it whenever you need it

## Creating ```query``` state

