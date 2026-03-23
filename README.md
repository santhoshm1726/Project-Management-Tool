// project.js
const express = require("express");
const app = express();
app.use(express.json());

let projects = [];
let projectId = 1;

// Create Project
app.post("/project", (req, res) => {
  const project = {
    id: projectId++,
    name: req.body.name,
    tasks: []
  };
  projects.push(project);
  res.send("Project created");
});

// Add Task
app.post("/task/:id", (req, res) => {
  const project = projects.find(p => p.id == req.params.id);
  if (project) {
    project.tasks.push({
      title: req.body.title,
      assignedTo: req.body.user,
      comments: []
    });
    res.send("Task added");
  } else {
    res.send("Project not found");
  }
});

// Add Comment
app.post("/comment/:pid/:tid", (req, res) => {
  const project = projects.find(p => p.id == req.params.pid);
  if (project && project.tasks[req.params.tid]) {
    project.tasks[req.params.tid].comments.push(req.body.comment);
    res.send("Comment added");
  } else {
    res.send("Error");
  }
});

// View Projects
app.get("/projects", (req, res) => {
  res.json(projects);
});

app.listen(3000, () => console.log("Server running on port 3000"));
