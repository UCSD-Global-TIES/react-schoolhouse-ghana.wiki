# Creating a New Component
## Directory
All components should be created and located in `react-schoolhouse-ghana/client/src/components`
## Files
- When creating a new component, make a new folder in the `components` directory, and name it using camel casing, e.g. ClassCard or SearchBar
- Within this folder, create a new file titled `index.js`
## Starter Code
You may use the following starter code in your `index.js` file:
```
import React from "react";
import { makeStyles } from "@material-ui/core/styles";

// Example imports
// import SubComponent from "../SubComponent";
// import Asset from "../../assets/asset.filext"
// import {____, ____, ____} from '@material-ui/core';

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
# Using Components
## Importing
### Within a Component
If you are importing and using a component within another component file (something in `react-schoolhouse-ghana/client/src/components`), you can import the subcomponent like so:\
`import SubComponent from "../SubComponent";`\
making sure to replace `SubComponent` with the actual name of the subcomponent
### In Other Documents
If you are importing and using a component in a file outside of the `components` directory, you must make sure the import path is relative and correct. For example, if importing a component into the `SubjectPage` file, which is located in `react-schoolhouse-ghana/client/src/pages/SubjectPage`, it is done like so:\
`import ComponentName from "../../components/ComponentName";`
## Passing Props (to a component)
To pass props to a component, use the prop name within the component opening tag, followed by the desired value: 
```
<ComponentName
    propOne = {variable}
    propTwo = {variableTwo}
    fullName = {`${firstName} ${LastName}`}
    boolean = {true}
>
</ComponentName>
```
## Using Props (in a component)
To use props within a component, make sure to include `props` as a parameter in the component function definition:
`function ComponentName(props) {}`
Then, you can use `props.propOne` in your component, like so:
```
function ComponentName(props) {
    return (
        <p>Full Name: {props.fullName}</p>
    );
}
export default ComponentName;
```
## Styling
The easiest way to apply styling is with `makeStyles`, as shown in the "Starter Code" section, e.g.\
`<ComponentName className={classes.classOne}></ComponentName>`\
However, if you need to do inline styling, you can do it like so:\
`<ComponentName style={{ color: "grey", textAlign: "center" }}></ComponentName>`