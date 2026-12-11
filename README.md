# AppTrack

An AI powered job application tracking automation that extracts relevant information from incoming emails and organizes it into an Excel table for efficient application data management.

## Why I Created AppTrack

As someone currently navigating the job market, I found it bizarre that I had to manually keep track of my applications when all of the information I needed was already sitting in my inbox.

I wanted to develop a solution that could understand the context of incoming emails rather than simply categorize them based on keywords. Since every company and recruitment platform communicates differently, I saw an opportunity to integrate AI into an automated workflow that could account for these inconsistencies.

After several hours of development, troubleshooting, and testing, AppTrack successfully documented a real job application without any manual intervention!

## How It Works

AppTrack uses Microsoft Power Automate and AI Builder to interpret incoming recruitment emails and extract the following information:

- Company name
- Position title
- Application date
- Application status

The extracted information is converted into structured JSON and evaluated through conditional logic to ensure that only relevant application data is inserted into the Excel table.

## Technologies Used

- Microsoft Power Automate
- Microsoft AI Builder
- Microsoft Outlook
- Microsoft Excel
- OneDrive
- Generative AI
- JSON

## Workflow Architecture

Incoming Email → HTML to Text → Custom AI Prompt → Parse JSON → Data Validation → Excel Table

## Current Functionality

AppTrack has been successfully tested with both simulated and real application correspondence. The automation is capable of interpreting different email formats and distinguishing relevant recruitment communications from unrelated emails.

## Future Development

I would love to continue building upon this project and eventually make it available as a reusable automation template for other job seekers.

- [x] Automated email processing
- [x] Contextual AI interpretation
- [x] Structured data extraction
- [x] Application status classification
- [x] Automated Excel integration
- [x] Real world testing
- [ ] Duplicate application prevention
- [ ] Automatic updates to existing application records
- [ ] Application performance dashboard
- [ ] Publicly accessible automation template
- [ ] Gmail integration

## About the Developer

My name is Kirstyn Navarro, and I have
