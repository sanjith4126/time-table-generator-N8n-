# College Timetable Generator — n8n Workflow

This project is an automated college timetable generator built using n8n.

## Features
- Upload Excel sheet with subjects and class data
- Prevents subject repetition in same class
- Avoids class time clashes
- Automatically generates timetable
- Returns timetable via webhook response

## Workflow Nodes Used
- Webhook Trigger
- Code Node (Data Preparation)
- Extract from XLSX
- Timetable Generation Logic
- Respond with Timetable

## How to Use
1. Import the workflow JSON into n8n
2. Run the webhook node
3. Upload the sample Excel file
4. Get generated timetable output

## Files Included
- workflow.json — n8n workflow export
- sample-timetable-input.xlsx — sample input file

## Built With
n8n automation platform
