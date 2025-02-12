client\src\pages\AccountPortal\AccountPortal.jsx

# AccountPortal Routing Documentation

## Overview
The `AccountPortal` component is responsible for rendering different portal views based on the `user.type` property. This routing mechanism ensures that users with different roles (e.g., Student, Teacher, Admin) are directed to their respective portal components.

## File Path
`AccountPortal` is located in:
```plaintext
/src/components/AccountPortal.jsx
```

## Import Statements
The component imports necessary styles and dependencies:
```javascript
import React from "react";
import "../../utils/flowHeaders.min.css";
import "./main.css";
import UserPortal from "./versions/user/UserPortal.jsx";
import { Redirect } from "react-router-dom";
```

## Routing Logic
The component defines a mapping between user roles and their respective components:
```javascript
const AdminRedirect = () => <Redirect to="/admin" />;
const UserRedirect = () => <Redirect to="/user" />;

const accountComponents = {
    Student: UserPortal,
    Teacher: UserRedirect,
    Admin: AdminRedirect
};
```
- `Student` users are directed to `UserPortal`. (will change to UserRedirect)
- `Teacher` and `Admin` users are redirected to different routes using `Redirect` from `react-router-dom`.
- ultimately, 'Teacher' is redirected to TeacherPortal and AdminPortal (note to J9, add more info about it in another doc...)

## Component Definition
```javascript
function AccountPortal(props) {
    const Component = accountComponents[props.user.type];
    return <Component />;
}
```
- The `AccountPortal` function receives `props`, where `props.user.type` determines the component to render.
- It dynamically assigns `Component` based on the user type and renders it.


## Notes
- blah blah,, feel free to add here

