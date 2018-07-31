**Note:** do not update ```state``` directly - mutating the ```state``` directly will now allow React to know that ```state``` actually changed. 


## ```setState()``` method
### 2 ways to use ```setState()``` method: 

**1.** Pass ```setState()``` a function, which will receive the previous state as a first argument:

```Javascript 
this.setState((prevState) => ({
 count: prevState.count + 1
}))
```
**object returned from a function** will be **merged** with the previous(current) state, and create anew state.

Use functional ```setState()``` when  the new state will **DEPENDS** on the previous state.

**2.** Pass ```serState()``` an object:

```Javascript 
this.setState({
  userName: 'Tyler'
})
```

**object** will be **merged** with the previous(current) state, and create anew state.

Use functional ```setState()``` when  the new state **DOES NOT DEPEND** on the previous state.

----------------------

# UI - fn(state)

when ```setState()``` invoked, React, by default will re-render the entire application and update the UI.

----------------------

### Delete contacts from contacts array: 

****
****
****
****
****
****
****
****
****
****

