client\src\pages\SubjectsPage\SubjectsPage.jsx

# Subject Resources Page Documentation

## Overview
The `SubjectsPage` component is responsible for displaying a list of learning resources associated with a specific subject. It is accessed through a dynamic route that includes a `SUBJECT_ID`, allowing users to view and interact with materials relevant to the chosen subject.

Example URL:
```
http://localhost:3000/subject/{SUBJECT_ID}/resources
```

This setup supports personalized content delivery and enables educators or admins to organize resources by subject.

---

## File Path
`SubjectsPage` is located in:
```
client/src/pages/SubjectsPage/SubjectsPage.jsx
```

---

## Import Statements
The component imports required hooks, styles, and custom components:
```jsx
import React, { useEffect, useState } from "react";
import { useParams } from "react-router-dom";
import ResourceCard from "../../components/ResourceCard.jsx";
import "./SubjectsPage.css";
```

---

## Routing Logic
- The page uses React Router's `useParams()` to extract the `SUBJECT_ID` from the URL.
- When the page loads, it triggers a fetch request (or similar logic) to retrieve subject-specific data.
- Resources are displayed using reusable components like `ResourceCard`.

Example:
```jsx
const { SUBJECT_ID } = useParams();

useEffect(() => {
    fetch(`/api/subjects/${SUBJECT_ID}/resources`)
        .then((res) => res.json())
        .then((data) => setResources(data));
}, [SUBJECT_ID]);
```

---

## Component Definition
```jsx
function SubjectsPage() {
    const { SUBJECT_ID } = useParams();
    const [resources, setResources] = useState([]);

    useEffect(() => {
        // Fetch resources based on subject ID
    }, [SUBJECT_ID]);

    return (
        <div className="subjects-page">
            <h1>Resources for {SUBJECT_ID}</h1>
            <div className="resources-list">
                {resources.map((res) => (
                    <ResourceCard key={res.id} resource={res} />
                ))}
            </div>
        </div>
    );
}
```
- The page renders a heading and a list of `ResourceCard` components for each resource.
- The `SUBJECT_ID` from the URL determines which subject's data to load.
- Resources are rendered inside a flex/grid layout defined by `SubjectsPage.css`.

---

## Found Bugs
- ❌ **Hardcoded placeholders**: Early versions used `{SUBJECT_ID_HERE}` as a string in the path instead of a dynamic ID.
- ❌ **No loading/error state**: The component does not currently display loading spinners or error messages if the fetch fails.
- ❌ **Empty state not handled**: If no resources exist for a subject, the page renders a blank section without messaging.
- ❌ **Missing subject title**: The subject name is not retrieved/displayed from the backend, only the `SUBJECT_ID` is shown.

