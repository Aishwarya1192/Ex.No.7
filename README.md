# Exno.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

# Register no: 212225060005

# Aim: To develop a prompt-based application using ChatGPT - To demonstrate how to create a prompt-based application to organize daily tasks, showing the progression from simple to more advanced prompt designs and their corresponding outputs.

# AI Tools Required: 
1. ChatGPT
2. Google Gemini
3. Python
4. Google Colab
 
# EXPLANATION
A Personal Productivity Assistant is an AI-driven tool that helps users stay organized and manage their time efficiently. By leveraging Large Language Models (LLMs), it interprets natural language instructions and delivers structured, practical responses.

The assistant handles task organization, scheduling, wellness reminders, and general questions, while also adapting its recommendations based on user feedback and stated preferences.

## Core Capabilities:

1. Daily Task Manager: Captures tasks in natural language, sorts them by priority, and summarizes pending work.
2. Smart Scheduler: Builds daily timetables, spots overlapping commitments, and suggests open time blocks.
3. Wellness Tips Generator: Offers practical advice on hydration, posture, physical activity, and screen breaks.
4. General Query Assistant: Responds to everyday study and productivity questions conversationally.
5. Preference Adaptation: Refines future schedules and tips based on user feedback and active context.

# PROCEDURE

# STEP 1 – DEFINE THE CORE REQUIREMENTS
The assistant is designed to perform the following functions:
1. Accept daily tasks written in natural language.
2. Categorize tasks based on priority and deadlines.
3. Generate reminders and end-of-day summaries.
4. Build realistic daily schedules.
5. Provide quick wellness recommendations.
6. Answer general queries clearly.
7. Adjust suggestions using user feedback and preferences.

# STEP 2 – CONSTRUCT PROMPTS USING CHATGPT
Prompts of increasing complexity are created to evolve the assistant's capabilities.

## 1. Simple Prompt
Prompt:
```
"Help me build a personal assistant to organize my day."
```

Generated Output:

Your Personal Assistant is set up!

I can help you:
* Create daily to-do lists.
* Track important deadlines.
* Prioritize urgent tasks.
* Plan your study and work hours.
* Keep track of unfinished work.

## 2. Basic Prompt
Prompt:
```
"Create a personal productivity assistant that organizes daily tasks, schedules reminders, and gives quick daily summaries. Keep the tone friendly and clear."
```

Generated Output:
The assistant serves as a simple daily planner where users can add tasks, mark priorities, set due times, and review a summary of completed and pending activities at any point in the day.

## 3. Detailed Prompt
Prompt:
```
"Act as a personal productivity assistant. Sort daily activities into High, Medium, and Low priority. Generate a practical timetable, list pending items, and offer one time-management tip. Use a supportive and concise tone."
```

Generated Output:
Daily Productivity Overview
* High Priority: Finish lab records and project documentation.
* Medium Priority: Practice coding problems and review lecture slides.
* Low Priority: Tidy up notes and plan tomorrow's checklist.

Daily Summary:
Tackle high-priority items first during peak focus hours, move to medium tasks in the afternoon, and wrap up with low-priority items before reviewing what's left.

## 4. Advanced Prompt
Prompt:
```
"Act as an intelligent Personal Productivity Assistant. Your responsibilities are:
1. Accept tasks using natural language.
2. Rank tasks by priority and deadline.
3. Build a conflict-free daily schedule.
4. Flag any overlapping appointments.
5. Provide tailored wellness tips (hydration, movement, screen breaks).
6. Answer general questions clearly.
7. Adapt schedules and advice based on user feedback and stated preferences.

Keep responses conversational and practical. Ask for any missing details before assuming times or deadlines."
```

Generated Output:
Personal Productivity Assistant – Dashboard

* Daily Task Manager:
  * Logs tasks from casual natural-language input.
  * Sorts items by urgency and deadline.
  * Tracks pending versus completed tasks.

* Smart Scheduler:
  * Generates structured daily timetables.
  * Detects overlapping events automatically.
  * Recommends suitable free time slots.

* Wellness Assistant:
  * Reminds you to stay hydrated.
  * Suggests short stretch or walk breaks.
  * Promotes balanced screen time.

* General Assistant:
  * Answers everyday academic and productivity questions.
  * Gives concise, actionable tips.
  * Adapts continuously to user feedback.

# STEP 3 – SIMULATE NATURAL USER INTERACTION
The assistant is tested across five common user scenarios.

## Interaction 1 – Adding a Daily Task
User Prompt:
```
"Remind me to finish my embedded systems lab record by 5:30 PM today."
```

AI Response:
Task Added!
* Task: Finish Embedded Systems Lab Record
* Deadline: 5:30 PM
* Priority: High
* Status: Pending

## Interaction 2 – Organizing Tasks

User Prompt:
```
"Sort my pending tasks by priority."
```

AI Response:
| Task | Priority|
| :--- | :---: |
| Finish Embedded Systems Lab Record | High |
| Prepare Mini-Project Poster Abstract | Medium |
| Clean Up Cloud Drive Folders | Low |

## Interaction 3 – Daily Schedule
User Prompt:
```
"Make a simple timetable for studying, project work, and short breaks."
```
AI Response:
| Time | Activity |
| :--- | :---: |
| 9:00 AM - 11:00 AM | Deep Study Session | 
| 11:00 AM - 11:15 AM | Break & Hydration | 
| 2:00 PM - 4:00 PM | Mini-Project Work | 
| 4:00 PM - 4:15 PM | Short Break |

## Interaction 4 – Wellness Suggestions

User Prompt:
```
"Give me a few simple wellness tips to stay fresh during long study hours."
```

AI Response:
* Keep a water bottle nearby and sip regularly.
* Stand up and stretch for 5 minutes every hour.
* Follow the 20-20-20 rule to reduce eye strain.
* Keep your back straight and screen at eye level.
* Take a short walk away from screens in the evening.

## Interaction 5 – General Queries

User Prompt:
```
"What's a simple way to avoid procrastination when starting a tough assignment?"
```

AI Response:
* Break the assignment into small 15-minute tasks.
* Put your phone in another room or on Do Not Disturb.
* Start with the easiest section to build momentum.
* Use a timer (like 25 minutes of focus, 5 minutes of rest).
* Set a clear, realistic goal for each study block.

# STEP 4 – COLLECT USER FEEDBACK

The assistant checks in with the user and adjusts the plan accordingly.

Prompt:
```
"Ask the user if the daily schedule works for them. Modify the timetable based on their feedback and show the updated plan."
```

Generated Output:
```
Assistant: Does this timetable fit your plans for today?

User: I'd like an extra hour for mini-project work in the afternoon.

Assistant: Got it! I have extended your afternoon mini-project block by one hour and shifted lower-priority tasks to later in the evening.
```

# STEP 5 – IMPLEMENT BASIC MEMORY / PREFERENCE ADAPTATION

Prompt:
```
"Keep track of the user's preferred study window, key priorities, and break length during this session, and apply them to future schedules."
```

Generated Output:
```
Saved Session Preferences:
* Peak Focus Time: Morning (9:00 AM – 11:00 AM)
* Top Priority: Mini-Project & Lab Work
* Preferred Break Length: 15 minutes
```

Assistant Response:

Going forward, your morning window will be reserved for heavy study, extra afternoon time will be set aside for project work, and 15-minute recharge breaks will be included automatically.

Note: This simulates preference adaptation using in-session context. Long-term memory across separate sessions requires a dedicated memory feature or external storage.

# STEP 6 – EXPECTED OUTPUT
The developed Personal Productivity Assistant delivers the following features:

1. Daily Task Manager: Captures tasks in natural language, sorts them by urgency and deadline, and provides clear daily summaries.
2. Smart Scheduler: Builds daily timetables, highlights overlapping commitments, and suggests free time slots.
3. Wellness Tips Generator: Shares practical reminders for hydration, movement, posture, and screen breaks.
4. General Query Assistant: Answers everyday questions in a clear, conversational style.
5. Preference Adaptation: Updates schedules and recommendations based on feedback and session context.

# CONCLUSION
This experiment demonstrates how to design a prompt-based Personal Productivity Assistant using ChatGPT. Progressing from simple to advanced prompts showed how adding role definitions, constraints, feedback loops, and context significantly improves the structure, relevance, and usability of LLM responses.

# RESULT
Thus, a prompt-based Personal Productivity Assistant was successfully designed and demonstrated using ChatGPT, showing the progression from simple to advanced prompt designs along with their corresponding outputs and adaptations.
