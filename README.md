 Weather Assistance – Automated Weather Notification System

 Project Overview

Weather Assistance is a personal automation project built using n8n that automatically retrieves weather information for Cebu and sends scheduled weather updates through Telegram.

The workflow helps reduce the need to manually check weather information by delivering organized weather notifications automatically.

 Problem

Checking weather conditions manually every day can be repetitive and inconvenient.

 Solution

I developed an n8n workflow that connects to an external weather API, extracts relevant weather information, formats the data into a readable message, and sends it to Telegram on a scheduled basis.

 Workflow Process

1. Schedule Trigger – Starts the workflow according to its configured schedule.
2. HTTP Request – Retrieves weather information from wttr.in.
3. Edit Fields – Extracts temperature, humidity, weather condition, and wind speed.
4. Code in JavaScript – Formats the extracted information into a readable notification.
5. Telegram – Sends the weather update.

 Technologies Used

- n8n
- Telegram Bot API
- wttr.in Weather Service
- HTTP Request
- JavaScript

 Project Files

- `Screenshots/` – Workflow overview, execution, and Telegram notification screenshots.
- `Documentation/` – Project documentation.
- `Workflow/` – Sanitized n8n workflow JSON.

 Key Features

- Scheduled weather updates
- Automated weather data retrieval
- Weather information extraction and formatting
- Telegram notifications

 Limitations

- Configured to retrieve weather information for Cebu.
- Uses the configured n8n schedule and timezone.
- Requires a working internet connection and valid Telegram credentials.

 Project Purpose

This project was developed for personal use to make daily weather checking more convenient while demonstrating practical workflow automation using n8n.

 Author

BS Information Technology Student | Aspiring Automation Professional
