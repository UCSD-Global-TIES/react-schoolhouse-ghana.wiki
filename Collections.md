_If you don't already have it installed, we highly recommend installing and setting up MongoDB Compass, it is a GUI for MongoDB that makes it much easier to work with, setup instructions can be found [here](https://www.mongodb.com/try/download/compass)_
# Model
When creating a new collection, we want to start by creating a model of it in `react-schoolhouse-ghana/models`. Create a new file in this directory, called `Name.js` (replacing Name with the name of the new collection, e.g. Account, Task, Student)
## Starter Code
- Replace 'Name' or 'name' with the name of the new collection
- Replace all of the fields to reflect the desired structure of the collection, the following fields are from `react-schoolhouse-ghana/models/Task.js` to show different types of fields
- These fields will correspond to the field names in the database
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
Next, create a new controller file for the collection in `react-schoolhouse-ghana/controllers` called `nameController.js`
## Starter Code
```
const Name = require('../models/Name');

const ip = require("ip")
const API_PORT = process.env.PORT || 3001;

module.exports = {
  createName: async (req, res) => {
    try {
      const { fieldOne, fieldTwo, fieldThree, fieldFour } = req.body;
      const name = new Name({ fieldOne, fieldTwo, fieldThree, fieldFour });
      await name.save();

      res.status(201).json(name);
    } catch (err) {
      res.status(500).json({ error: err.message });
    }
  },

  getName: async (req, res) => {
    try {
      const names = await Name.find({ subject: req.params.sid });
      res.status(200).json(tasks);
    } catch (err) {
      res.status(500).json({ error: err.message });
    }
  },

  updateTask: async (req, res) => {
    try {
      const task = await Task.findByIdAndUpdate(req.params.taskId, req.body, { new: true });
      res.status(200).json(task);
    } catch (err) {
      res.status(500).json({ error: err.message });
    }
  },

  deleteTask: async (req, res) => {
    try {
      const task = await Task.findByIdAndDelete(req.params.taskId);
      const subject = await Subject.findById(task.subject);
      subject.tasks.pull(task._id);
      await subject.save();

      res.status(200).json({ message: 'Task deleted' });
    } catch (err) {
      res.status(500).json({ error: err.message });
    }
  }
};
```
# API
## Routes
## API
