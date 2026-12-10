# Exno.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

# Date:
# Register no.
# Aim: To develop a prompt-based application using ChatGPT - To demonstrate how to create a prompt-based application to organize daily tasks, showing the progression from simple to more advanced prompt designs and their corresponding outputs.

#AI Tools Required: 
ChatGPT
Google Gemini
Claude

# Explanation:
Prompt-based applications use Large Language Models (LLMs) to understand natural-language instructions and generate useful responses based on user requirements.

In this experiment, a Student Study Planner and Productivity Assistant is developed. The application helps a student organize subjects, create study schedules, prioritize assignments, generate revision plans, suggest study breaks, and answer academic productivity-related queries.

The application demonstrates how a simple prompt can gradually be enhanced with user context, constraints, priorities, and output-format requirements to produce more useful responses.
Prompt:
"Design a personal productivity assistant that can help manage daily tasks, schedule reminders, suggest wellness tips, and answer general queries. The assistant should interact using natural language and be adaptable to the user’s changing preferences over time."
PROMPT DESIGN AND EXECUTION
Stage 1: Basic Prompt
Prompt:
"Act as a student productivity assistant. Create a simple study plan for today containing study sessions, breaks, and revision time."
<img width="586" height="367" alt="image" src="https://github.com/user-attachments/assets/ce9b05e5-9fe4-439f-a1b4-76e478c86f98" />
Stage 2: Context-Based Prompt
Prompt:
"Act as my personal study planner. I need to study Python programming, Digital Electronics, and Cloud Computing today. I have 4 hours available. Give higher priority to Python programming and include short breaks between sessions."

Example LLM Response
<img width="512" height="341" alt="image" src="https://github.com/user-attachments/assets/eb6174d1-6054-4015-9dc8-0ffd05776fb2" />
<img width="538" height="437" alt="image" src="https://github.com/user-attachments/assets/8178a0e6-2beb-48dc-b88d-1d97201ae1a3" />
Observation:
The advanced prompt produced a more structured response because it included:

User role
Available time
Subject priorities
Session duration
Difficulty preference
Output expectations

Procedure:
Identify the personal problem to be solved using an LLM.
Select academic planning as the application area.
Define the main assistant features.
Create simple prompts for basic study planning.
Refine prompts by adding subjects, priorities, deadlines, and available study time.
Generate responses using ChatGPT or other LLM tools.
Develop a simple web-based interface to simulate interaction with the assistant.
Allow the user to enter tasks and priorities.
Generate a study plan based on the entered information.
Modify future recommendations according to user preferences.
Analyze how prompt refinement improves output quality.
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>AI Student Study Planner</title>

<style>
body {
    font-family: Arial, sans-serif;
    background: #f3f6fb;
    margin: 0;
    padding: 30px;
}

.container {
    max-width: 850px;
    margin: auto;
    background: white;
    padding: 25px;
    border-radius: 12px;
    box-shadow: 0 4px 18px rgba(0,0,0,0.08);
}

h1 {
    text-align: center;
    color: #243b67;
}

.description {
    text-align: center;
    color: #666;
    margin-bottom: 25px;
}

.input-row {
    display: flex;
    gap: 10px;
    margin-bottom: 15px;
}

input, select {
    padding: 10px;
    border: 1px solid #ccc;
    border-radius: 6px;
}

input {
    flex: 1;
}

button {
    padding: 10px 16px;
    border: none;
    border-radius: 6px;
    background: #315efb;
    color: white;
    cursor: pointer;
}

button:hover {
    background: #2449cf;
}

.task {
    display: flex;
    justify-content: space-between;
    padding: 10px;
    margin: 6px 0;
    background: #f6f7fa;
    border-radius: 6px;
}

.high {
    border-left: 5px solid #e74c3c;
}

.medium {
    border-left: 5px solid #f39c12;
}

.low {
    border-left: 5px solid #2ecc71;
}

.plan {
    margin-top: 25px;
}

.plan-item {
    background: #eef3ff;
    padding: 12px;
    margin: 8px 0;
    border-radius: 6px;
}

.tip {
    margin-top: 20px;
    padding: 12px;
    background: #fff8df;
    border-radius: 6px;
}
</style>
</head>

<body>

<div class="container">

<h1>AI Student Study Planner</h1>

<p class="description">
Add your subjects or academic tasks and generate a personalized study plan.
</p>

<div class="input-row">

<input
type="text"
id="taskInput"
placeholder="Enter task, e.g. Python coding practice">

<select id="priority">

<option value="high">High Priority</option>
<option value="medium">Medium Priority</option>
<option value="low">Low Priority</option>

</select>

<button onclick="addTask()">Add Task</button>

</div>

<h3>My Tasks</h3>

<div id="taskList"></div>

<div style="margin-top:20px;">

<label>
Available Study Time:
</label>

<select id="hours">

<option value="2">2 Hours</option>
<option value="3">3 Hours</option>
<option value="4" selected>4 Hours</option>
<option value="5">5 Hours</option>
<option value="6">6 Hours</option>

</select>

<button onclick="generatePlan()">
Generate Study Plan
</button>

</div>

<div class="plan">

<h3>Generated Study Plan</h3>

<div id="studyPlan">
Add tasks and click "Generate Study Plan".
</div>

</div>

<div class="tip" id="tip">
Productivity Tip: Complete high-priority activities when your concentration level is highest.
</div>

</div>

<script>

let tasks = [];

function addTask() {

    const taskInput =
        document.getElementById("taskInput");

    const priority =
        document.getElementById("priority").value;

    const text =
        taskInput.value.trim();

    if (text === "") {
        alert("Please enter a study task.");
        return;
    }
    tasks.push({
        task: text,
        priority: priority
    });

    taskInput.value = "";

    displayTasks();
}

function displayTasks() {

    const taskList =
        document.getElementById("taskList");

    taskList.innerHTML = "";

    tasks.forEach((item, index) => {

        const taskDiv =
            document.createElement("div");

        taskDiv.className =
            "task " + item.priority;

        taskDiv.innerHTML = `
            <span>${item.task}</span>

            <span>
            ${item.priority.toUpperCase()}
            <button onclick="removeTask(${index})">
            Remove
            </button>
            </span>
        `;

        taskList.appendChild(taskDiv);
    });
}

function removeTask(index) {

    tasks.splice(index, 1);

    displayTasks();
}

function generatePlan() {

    if (tasks.length === 0) {

        alert("Please add at least one task.");

        return;
    }


    const totalHours =
        parseInt(
        document.getElementById("hours").value
        );

    const totalMinutes =
        totalHours * 60;

    const priorityValue = {
        high: 3,
        medium: 2,
        low: 1
    };

    tasks.sort(
        (a, b) =>
        priorityValue[b.priority]
        -
        priorityValue[a.priority]
    );

    let breakTime =
        (tasks.length - 1) * 10;

    let availableMinutes =
        totalMinutes - breakTime;

    let sessionLength =
        Math.floor(
        availableMinutes / tasks.length
        );

    const studyPlan =
        document.getElementById("studyPlan");

    studyPlan.innerHTML = "";

    tasks.forEach((item, index) => {

        const block =
            document.createElement("div");

        block.className =
            "plan-item";

        block.innerHTML =
        `<strong>Session ${index + 1}</strong><br>
        ${item.task}<br>
        Duration: ${sessionLength} minutes<br>
        Priority: ${item.priority}`;

        studyPlan.appendChild(block);

        if (index < tasks.length - 1) {

            const breakBlock =
                document.createElement("div");

            breakBlock.className =
                "plan-item";

            breakBlock.innerHTML =
                "<strong>Break:</strong> 10 minutes";

            studyPlan.appendChild(
                breakBlock
            );
        }

    });

    generateTip();
}
Tasks entered by the user:

Complete Python programming exercise – High Priority
Prepare Digital Electronics notes – Medium Priority
Complete laboratory record – High Priority
Revise Cloud Computing concepts – Low Priority
Available study time:
Expected Output:
<img width="513" height="342" alt="image" src="https://github.com/user-attachments/assets/a63f7d2e-4b66-473b-b807-b7ffcd76af5c" />
Personalization and Preference Adaptation:
The assistant can be improved by remembering user preferences such as:

Preferred study duration
Frequently studied subjects
Preferred break duration
Most productive study time
Difficult subjects
Preferred learning method
For example, if the user repeatedly prefers 50-minute study sessions with 10-minute breaks, future prompts can automatically include this preference.

PROMPT PROGRESSION ANALYSIS:
<img width="540" height="227" alt="image" src="https://github.com/user-attachments/assets/03d17679-a97e-4005-b1c0-4a41080af4a0" />
Observations:
Simple prompts produced general responses.
Adding specific requirements improved the usefulness of the generated output.
Giving priorities helped the LLM arrange important activities first.
Defining available time prevented unrealistic schedules.
Specifying the desired output format made the response easier to understand.
Persona-based prompting helped the LLM behave like an academic productivity assistant.
LLM-generated recommendations can be modified easily when user requirements change.
Advantages:
Reduces time spent manually creating study schedules.
Allows interaction using natural language.
Generates personalized plans.
Can easily adapt to changing user requirements.
Helps prioritize important academic activities.
Demonstrates practical applications of prompt engineering.
Limitations:
LLM responses depend strongly on the clarity of the prompt.
Generated schedules may require manual verification.
Actual reminders require integration with calendar or notification services.
User preference memory requires storage or database support.
AI recommendations should not completely replace the user's own judgment.
Conclusion:
The experiment demonstrated the development of a prompt-based Student Study Planner using Large Language Models. Different levels of prompt design were tested, starting from simple instructions and progressing toward contextual and constraint-based prompts. The results showed that detailed prompts containing priorities, available time, and clear output requirements generated more personalized and useful responses.

Result:
A prompt-based Student Study Planner was successfully designed and implemented. The experiment demonstrated how Large Language Models can be used to organize academic tasks, generate personalized study schedules, provide productivity suggestions, and adapt responses according to user requirements.
