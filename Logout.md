# Logout Functionality Overview

## Introduction
The logout functionality makes it so the user can sign out of their account, clearing their session(cookies) and redirecting them to the login page by clicking the logout icon on the side bar. Used in `App.js` and is used in various components like `NavBar`, and pages such as `AdminPortal`, `UserPortal`, `TeacherPortal`, and `SubjectsPage`.

## Implementation Details

### Logout Function in `App.js`
The `handleLogout` function is defined in `App.js` and is responsible for handling session termination and user redirection:

```javascript
const handleLogout = () => {
    API.destroySession().then(() => {
      setUserInfo(null); // Clear user info
      Cookies.remove('user_sid'); // Remove session cookie
      window.location.href = "/login"; // Redirect to login page
    });
};
```

#### Breakdown of `handleLogout`:
1. **Session Termination:** Calls `API.destroySession()`, which sends a request to the backend to destroy the user's session.
2. **State Update:** Sets `userInfo` to `null`, effectively logging the user out in the front-end state.
3. **Cookie Removal:** Deletes the `user_sid` cookie, preventing re-authentication via session persistence.
4. **Redirection:** Navigates the user to the login page (`/login`).

### Logout Integration in `App.js`
The `handleLogout` function is passed as a prop to multiple components via `ProtectedRoute` and `Route`:

```javascript
<ProtectedRoute path="/user" component={UserPortal} logout={handleLogout} user={userInfo} />
<ProtectedRoute path="/subject/:id" component={SubjectPage} logout={handleLogout} user={userInfo} />
<ProtectedRoute path="/edit" component={AdminPortal} logout={handleLogout} user={userInfo} />
<Route path="/assessment/:id" component={AssessmentPage} logout={handleLogout} user={userInfo} />
```

This allows different components to access the `logout` function and invoke it when needed.

### Logout Button in `NavBar`
The logout button is rendered in `NavBar` when a user is logged in. It triggers the `logout` when clicked:

```javascript
{props.user ?
    <ButtonGroup variant="contained" color="inherit">
        <Tooltip title="Sign out" interactive>
            <Button onClick={props.logout} variant="outlined" border="white" color="white" disableElevation>
                <div className={classes.hoveringText}>Sign out</div>
                <FontAwesomeIcon className={classes.navIcon} icon={faSignOutAlt} size="lg" />
            </Button>
        </Tooltip>
    </ButtonGroup>
    :
    <div> </div>
}
```

### Logout in Various Components
In `AdminPortal.jsx`, `TeacherPortal`, `UserPortal`, and `SubjectsPage`, the logout function is included in the `props` object:

```javascript
const { logout } = props;
```

```javascript
const documentMenuItems = [
    {
      label: "Log Out",
      iconPath: LogoutIcon,
      clickHandler: logout,
    },
];
```

## Summary
The logout functionality is implemented as `handleLogout` in `App.js`, and is then used in different elements and portals.
