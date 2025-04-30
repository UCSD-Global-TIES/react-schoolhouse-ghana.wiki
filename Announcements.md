<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Announcement Card Component</h1>
<h2>Overview</h2>
<p>The <code inline="">AnnouncementCard</code> component is a UI element that displays an announcement in a card format. It allows users to view an announcement's title, creation date, and access additional details through the <code inline="">AnnouncementViewer</code>. This component supports interactions such as opening the announcement details, editing (for authorized users - teachers/admin), and deletion.</p>
<h2>Features</h2>
<ul>
<li>Displays announcement title and creation date.</li>
<li>Clickable to open the full announcement in a modal (<code inline="">AnnouncementViewer</code>).</li>
<li>Shows action icons (edit and delete) for Admins and Teachers.</li>
</ul>
<h2>Implementation</h2>
<h3>Importing the Component</h3>
<pre><code class="language-javascript">import AnnouncementCard from "../AnnouncementCard";
</code></pre>
<h3>Props</h3>

Prop | Type | Description
-- | -- | --
name | string | The title of the announcement.
createdAt | string | The creation date of the announcement.
handleDocument | function | Function to handle document opening and closing.
handleSelect | function | Function to handle document selection (e.g., for deletion).
document | object | The full announcement document object.
user | object | The user object containing role information.


<h2>Conclusion</h2>
<p>The <code inline="">AnnouncementCard</code> and <code inline="">AnnouncementViewer</code> components work together to provide an interface for viewing and managing announcements. Admins and teachers have additional privileges for editing and deleting announcements.</p>
</body>
</html>

---

## Found Bugs
- ❌ **Max 5 Announcements Displayed**: At most 5 announcements displayed. To view newer announcements, must delete the older ones.