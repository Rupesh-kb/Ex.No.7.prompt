# Exno.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

# Register no.:212224060223

## Aim

To develop a prompt-based application using ChatGPT to organize daily tasks, schedule reminders, suggest wellness tips, and answer general queries by demonstrating the progression from simple to advanced prompt designs and their corresponding generated outputs.

## 1. AI Tools Required

- ChatGPT

## 2. Introduction

A Personal Productivity Assistant is an AI-based application that helps users manage their daily activities. It can organize tasks, schedule reminders, provide wellness suggestions, and answer general questions.

In this experiment, ChatGPT is used to develop a prompt-based personal assistant. Different prompting techniques are used, starting from simple prompts and moving towards advanced prompts. The generated responses are compared to understand how prompt design improves the quality of AI outputs.

## 3. Core Requirements

1. Daily Task Manager – Add, organize, and prioritize daily tasks.
2. Smart Scheduler – Schedule activities and reminders.
3. Wellness Tips Generator – Suggest health and productivity tips.
4. General Query Assistant – Answer everyday questions.
5. Preference Adaptation – Adjust responses based on user preferences.

## 4. Prompt Engineering Techniques and Generated Outputs

### Prompt 1: Simple Prompt

**Prompt:**

```text
Create a personal productivity assistant
that helps users manage their daily tasks.
```

**Generated Output:**

```text
PERSONAL PRODUCTIVITY ASSISTANT

Hello! I am your Personal Productivity Assistant.

I can help you with:

1. Adding and managing daily tasks.
2. Organizing tasks based on priority.
3. Planning your daily activities.
4. Tracking completed and pending tasks.
5. Improving your daily productivity.

You can start by telling me the tasks
you need to complete today.
```

### Prompt 2: Detailed Prompt

**Prompt:**

```text
Design a personal productivity assistant
with the following features:

1. Manage daily tasks.
2. Schedule reminders.
3. Suggest wellness tips.
4. Answer general queries.

Provide the features in a structured format
with simple explanations.
```

**Generated Output:**

```text
PERSONAL PRODUCTIVITY ASSISTANT

1. DAILY TASK MANAGER

Users can add daily activities such as completing
assignments, studying subjects and attending meetings.

Tasks can be organized into high, medium and low
priority categories.

2. SMART SCHEDULER

Users can plan their daily activities and set
reminders for important work.

Example:
6:00 AM - Wake up
9:00 AM - Attend college
4:00 PM - Complete assignments
7:00 PM - Practice programming

3. WELLNESS TIPS GENERATOR

The assistant provides useful suggestions:

- Drink enough water.
- Take regular breaks.
- Exercise for at least 20 minutes.
- Maintain a proper sleep schedule.

4. GENERAL QUERY ASSISTANT

Users can ask questions related to studies,
technology, productivity and everyday activities.

The assistant provides simple and useful answers.
```

### Prompt 3: Persona-Based Prompt

**Prompt:**

```text
Act as a professional personal productivity
assistant.

Help a college student manage daily activities.
Organize tasks based on priority and deadlines.
Suggest suitable study schedules and wellness tips.
Use simple English and provide practical suggestions.
```

**Generated Output:**

```text
PERSONAL STUDY AND PRODUCTIVITY ASSISTANT

Hello Student! Here is your daily productivity plan.

HIGH PRIORITY:
1. Complete pending college assignments.
2. Prepare for upcoming examinations.
3. Submit project work before the deadline.

MEDIUM PRIORITY:
1. Practice Python programming.
2. Revise previously studied topics.
3. Read technical articles.

LOW PRIORITY:
1. Organize study materials.
2. Clean your workspace.
3. Explore new learning resources.

DAILY STUDY SCHEDULE:

6:30 AM - Wake up and exercise
8:00 AM - Prepare for college
9:00 AM - Attend college
4:00 PM - Complete assignments
6:00 PM - Programming practice
7:30 PM - Revise subjects
9:00 PM - Relax and prepare for tomorrow

WELLNESS TIPS:

- Take a short break after every study session.
- Drink enough water.
- Avoid unnecessary mobile usage.
- Maintain proper sleep habits.

MY SUGGESTION:

Complete high-priority tasks first.
Avoid postponing assignments and maintain
a consistent study routine.
```

### Prompt 4: Advanced Context-Based Prompt

**Prompt:**

```text
You are an intelligent personal productivity assistant.

User Preferences:
- College student
- Interested in programming
- Needs help with assignment management
- Prefers simple reminders

Tasks:
1. Organize academic tasks by priority.
2. Schedule study sessions.
3. Suggest short wellness breaks.
4. Display pending tasks.
5. Adapt suggestions based on user feedback.

Provide a daily schedule with priorities,
time slots and useful suggestions.
```

**Generated Output:**

```text
====================================
PERSONAL PRODUCTIVITY ASSISTANT
====================================

USER PROFILE:
Occupation: College Student
Interest: Programming and Technology
Main Goal: Academic Productivity

1. TODAY'S PRIORITY TASKS

HIGH PRIORITY:
- Complete pending assignments.
- Prepare for upcoming examinations.

MEDIUM PRIORITY:
- Practice Python programming.
- Work on technical projects.

LOW PRIORITY:
- Organize notes.
- Explore additional learning resources.

2. DAILY SCHEDULE

6:30 AM - Wake up and exercise
8:00 AM - Get ready for college
9:00 AM - Attend college
4:00 PM - Complete assignments
5:30 PM - Take a short break
6:00 PM - Practice programming
7:30 PM - Revise important subjects
8:30 PM - Review completed tasks
9:00 PM - Prepare tomorrow's schedule

3. PENDING TASKS

- Complete Python assignment.
- Revise important examination topics.
- Finish project documentation.

4. WELLNESS RECOMMENDATIONS

- Drink water regularly.
- Take a 5-10 minute break between study sessions.
- Avoid excessive screen time.
- Get sufficient sleep.

5. PERSONALIZED SUGGESTION

Since you are interested in programming,
use your evening study time for coding practice.

Complete important assignments before starting
new activities.

6. DAILY PRODUCTIVITY GOAL

Complete at least three important tasks today.

====================================
HAVE A PRODUCTIVE DAY!
====================================
```

## 5. Python Implementation
```python
# Personal Productivity Assistant
tasks = []
# Add a new task
def add_task():
    task = input("Enter your task: ")
    priority = input("Enter priority (High/Medium/Low): ")
    tasks.append({
        "task": task,
        "priority": priority,
        "status": "Pending"
    })
    print("Task added successfully!")
# Display all tasks
def view_tasks():
    print("\nYOUR DAILY TASKS")
    if not tasks:
        print("No tasks available.")
        return
    for i, task in enumerate(tasks, 1):
        print(i, task["task"],
              "-", task["priority"],
              "-", task["status"])
# Mark task as completed
def complete_task():
    view_tasks()
    if not tasks:
        return
    try:
        number = int(input("Enter task number: "))

        if 1 <= number <= len(tasks):
            tasks[number - 1]["status"] = "Completed"
            print("Task completed successfully!")
        else:
            print("Invalid task number.")
    except ValueError:
        print("Please enter a valid number.")
# Wellness tips
def wellness_tips():
    print("\nWELLNESS TIPS")
    print("1. Drink enough water.")
    print("2. Take regular study breaks.")
    print("3. Exercise daily.")
    print("4. Get proper sleep.")
# Main menu
def main():
    while True:
        print("\nPERSONAL PRODUCTIVITY ASSISTANT")
        print("1. Add Task")
        print("2. View Tasks")
        print("3. Complete Task")
        print("4. Wellness Tips")
        print("5. Exit")
        choice = input("Enter your choice: ")
        if choice == "1":
            add_task()
        elif choice == "2":
            view_tasks()
        elif choice == "3":
            complete_task()
        elif choice == "4":
            wellness_tips()
        elif choice == "5":
            print("Thank you for using the assistant!")
            break
        else:
            print("Invalid choice. Try again.")
if __name__ == "__main__":
    main()
```

## 6. Sample Program Output

```text
PERSONAL PRODUCTIVITY ASSISTANT

1. Add Task
2. View Tasks
3. Complete Task
4. Wellness Tips
5. Exit

Enter your choice: 1

Enter your task: Complete Python assignment
Enter priority (High/Medium/Low): High

Task added successfully!

Enter your choice: 2

YOUR DAILY TASKS

1 Complete Python assignment - High - Pending

Enter your choice: 4

WELLNESS TIPS

1. Drink enough water.
2. Take regular study breaks.
3. Exercise daily.
4. Get proper sleep.

Enter your choice: 5

Thank you for using the assistant!
```

## 7. Comparison of Prompting Techniques

| Prompting Technique | Generated Output | Improvement |
|---|---|---|
| Simple Prompt | Basic assistant introduction and features | Starting level |
| Detailed Prompt | Organized features and sample schedule | More structured |
| Persona-Based Prompt | Student-focused timetable and priorities | Role-specific |
| Advanced Context-Based Prompt | Personalized plan with pending tasks and wellness tips | More contextual and detailed |


## 8. Expected Features and Outputs

### 1. Daily Task Manager
- Accepts daily tasks.
- Organizes tasks based on priority.
- Displays pending and completed tasks.
- Helps users manage daily activities.

### 2. Smart Scheduler
- Helps users plan daily activities.
- Organizes study sessions and appointments.
- Identifies possible schedule conflicts when scheduling data is available.

### 3. Wellness Tips Generator
- Suggests hydration reminders.
- Encourages regular exercise.
- Recommends short breaks.
- Provides healthy study habits.

### 4. General Query Assistant
- Answers general questions.
- Provides simple explanations.
- Helps users with everyday information.

## 10. Analysis

The simple prompt generated a basic introduction to the productivity assistant. The detailed prompt provided more information about its features. The persona-based prompt generated a study timetable suitable for a college student. The advanced context-based prompt produced a more complete productivity plan by considering user interests, priorities, pending tasks and wellness requirements.

This experiment shows that adding clear instructions, roles and user context improves the relevance and usefulness of ChatGPT responses.

## 11. Conclusion

In this experiment, a prompt-based Personal Productivity Assistant was developed using ChatGPT and Python. Different prompting techniques, including simple, detailed, persona-based, and advanced context-based prompting, were demonstrated. The application helps users organize daily tasks, manage priorities, and receive wellness suggestions. This experiment helped understand how prompt engineering can be used to develop practical AI-based applications.

## Result

The prompt-based Personal Productivity Assistant prototype was successfully developed. Different prompting techniques were tested, and their generated outputs were compared. The experiment demonstrated how ChatGPT can be used to organize daily tasks, provide reminders, suggest wellness tips, and improve user interaction through prompt engineering.

