# Creating a New Component
## Directory
All components should be created and located in `react-schoolhouse-ghana/client/src/components`
## Files
- When creating a new component, make a new folder in the `components` directory, and name it using camel casing, e.g. ClassCard or SearchBar
- Within this folder, create a new file titled `index.js`
## File Structure
You may use the following starter code in your `index.js` file:
```
import React from "react";
import { makeStyles } from "@material-ui/core/styles";

const useStyles = makeStyles({

    // TODO: replace with appropriate classes and styling
    classOne: {
        fontSize: '2rem';
    }
    // To use props in styling (example):
    iconContainer:(props) =>({ 
        display: props.editable ? 'flex' : 'none',
    })

});

function ComponentName(props) {
    const classes = useStyles();
    
    return (
        <>
            <p className={classes.classOne}>TESTING</p>
        </>
    );
}

export default ComponentName;
```