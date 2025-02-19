_If you don't already have it installed, we highly recommend installing and setting up MongoDB Compass, it is a GUI for MongoDB that makes it much easier to work with, setup instructions can be found [here](https://www.mongodb.com/try/download/compass)_
# Model
When creating a new collection, we want to start by creating a model of it in `react-schoolhouse-ghana/models`. Create a new file in this directory, called `Name.js` (replacing Name with the name of the new collection, e.g. Account, Task, Student)
## Starter Code
- Replace 'Name' or 'name' with the name of the new collection
- Replace all of the fields to reflect the desired structure of the collection, the following fields are from `react-schoolhouse-ghana/models/Task.js` to show different types of fields
```
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

const nameSchema = new Schema({
  title: {
    type: String,
    required: true
  },
  description: {
    type: String
  },
  dueDate: {
    type: Date
  },
  status: {
    type: String,
    enum: ['pending', 'completed'],
    default: 'pending'
  },
  subject: {
    type: Schema.Types.ObjectId,
    ref: 'Subject',
    required: true
  }
}, { timestamps: true });

const Name = mongoose.model('Name', nameSchema);

module.exports = Name;
```
# Controller
Next, 
# API
## Routes
## API
