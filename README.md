# 🍽️ Hunger Hotline

A restaurant discovery chatbot that helps users explore Kuala Lumpur's food scene and find places to eat based on their preferences.

**Hunger Hotline** is an AI-powered restaurant recommendation chatbot developed using Botpress. It guides users through a personalised conversation to discover restaurants across four popular Kuala Lumpur districts: Bukit Bintang, KLCC, KL Sentral, and Pasar Seni.

![Hunger Hotline logo](./screenshots/hunger-hotline-logo.png)

## 🤖 Project Overview

The chatbot collects user preferences and uses them to filter a restaurant database, presenting relevant recommendations through interactive carousel cards.

## 🚀 Try the Chatbot

Experience the deployed Hunger Hotline chatbot:

[**Launch Hunger Hotline**](https://cdn.botpress.cloud/webchat/v3.6/shareable.html?configUrl=https://files.bpcontent.cloud/2026/03/02/18/20260302182529-GR4WKRLO.json)

### Key Features

- Personalised welcome and user-name capture.
- Restaurant discovery across four KL districts.
- Halal and non-halal dietary preferences.
- Multiple budget categories and cuisine options.
- AI-assisted interpretation of food cravings and dining vibes.
- Interactive restaurant carousels with images, ratings, and descriptions.
- Google Maps links for restaurant navigation.
- **Surprise Me!** feature for random restaurant recommendations.
- Search-again options and alternative results when no specific match is found.

## 🛠️ Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Botpress v3.6 | Chatbot development, workflow design, and deployment |
| JavaScript | Custom filtering logic and data processing |
| Botpress AI Task Cards | AI-assisted input interpretation and normalisation |
| Botpress Tables | Restaurant database management |
| Microsoft Excel | Restaurant data preparation and organisation |
| Google Maps | Restaurant navigation integration |

## ⚙️ Workflow & Database

The main conversation workflow connects the user's preferences to the restaurant filtering and recommendation process.

![Main Botpress workflow](./screenshots/main-workflow-overview.png)

The conversation flow guides users through location, dietary preference, budget, cuisine, and optional dish or vibe requests.

![Chatbot conversation flowchart](./screenshots/conversation-flowchart.png)

The restaurant data was provided by team members for their respective districts, then combined and integrated into the Botpress table.

![Restaurant database](./screenshots/restaurant-database.png)

## 🍜 Interactive Recommendations

AI-assisted input handling helps interpret free-text food preferences, while the recommendation workflow displays restaurant information through carousel cards.

![AI-powered preference input](./screenshots/ai-powered-preference-input.png)

![Restaurant carousel configuration](./screenshots/restaurant-carousel-configuration.png)

Users can search again, finish the session, or try the **Surprise Me!** option.

![Post-search options](./screenshots/post-search-options.png)

## 🎨 My Contributions

My primary responsibility focused on chatbot development, database integration, and visual design, contributing 60% of the operational chatbot workload.

- **Chatbot Development**
  - Built the main Botpress workflow consisting of 25 logic nodes.
  - Translated the team's planned conversation flow into a working chatbot.
  - Connected workflow nodes and configured conversation paths.
  - Integrated interactive elements, including restaurant carousels.
- **Database Integration**
  - Combined restaurant datasets provided by team members for their respective KL districts.
  - Cleaned and standardised restaurant data.
  - Integrated the compiled dataset into Botpress to support filtering and recommendation functions.
- **Visual Design & Branding**
  - Designed the original Hunger Hotline logo.
  - Developed the chatbot's orange-themed visual identity.
  - Worked on the presentation and arrangement of interactive chatbot elements.

## 👥 Team Project

Hunger Hotline was developed as a four-member university group project.

The project involved collaborative planning, restaurant data collection, chatbot development, documentation, and video demonstration.

My individual contributions focused primarily on the main chatbot workflow, database integration, and visual branding.

## 📁 Project Files

The exported Botpress project is included in [`project-files/`](./project-files/).

## 📌 Disclaimer

This repository is intended for educational and portfolio purposes. Hunger Hotline was developed as a university group project. The materials shared here highlight selected parts of the project and my individual contributions. The original chatbot was developed collaboratively by a four-member team, and contributions from other team members are acknowledged.
