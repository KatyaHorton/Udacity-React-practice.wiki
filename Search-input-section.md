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


# EUREKA (BINGO/CRACKED IT)!!! 
## The reason they are called Controlled Components is because the React is controlling the state of the FORM!
## The source of truth for the form state lives inside of a component's state, rather than inside of the DOM.

```Javascript
class NameForm extends React.Component {
 state = {  email: '' }
 handleChange = (event) => 
  this.setState({email: event.target.value })
 render () {
  return (
   <form>
    <input type='text' value={this.state.email}>
   </form>
)}}
```

### We can update the state in the input field only if we update the email property of the component state :) 
If we want the input field to change we can create a handleChange method that ```setState()``` to update the email address:
- if input field changes 
- we call ```handleChange()``` method by passing it to the ```onChange``` attribute. 







