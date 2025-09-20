# MoodPalette-7-Daily-Mood-Tracker-4f8055c1-9a90-4fcb-8a0e-5d7b788712d8-React

A simple and visually appealing web app that allows users to log their daily moods and view them as a colorful calendar heatmap.

## Tech Stack

- React

## Requirements

- Mood selection interface using emoji or color buttons for mood selection
- Calendar heatmap display mapping moods to colors on a monthly grid
- Local storage persistence to save moods after page refresh

## Installation

1. Clone the repository:

   bash
   git clone https://github.com/your-username/MoodPalette-7-Daily-Mood-Tracker-4f8055c1-9a90-4fcb-8a0e-5d7b788712d8-React.git
   
2. Navigate into the project directory:

   bash
   cd MoodPalette-7-Daily-Mood-Tracker-4f8055c1-9a90-4fcb-8a0e-5d7b788712d8-React
   
3. Install dependencies:

   bash
   npm install
   
4. Start the development server:

   bash
   npm start
   

No additional environment variables are required for local storage persistence.

## Usage

1. Open your browser to `http://localhost:3000`.
2. Select your mood for the current day using the emoji or color buttons.
3. View your mood entries displayed on the calendar heatmap.
4. Moods are saved automatically and will persist after page refresh.

## Implementation Steps

1. Initialize a new React application using Create React App.
2. Create a `MoodSelector` component with emoji or colored buttons for mood input.
3. Build a `CalendarHeatmap` component that maps stored moods to specific colors on a grid.
4. Implement localStorage hooks to save and retrieve daily mood entries.
5. Integrate `MoodSelector` and `CalendarHeatmap` in `App.js` and manage state at the top level.
6. Apply responsive and accessible styling to ensure a clean, user-friendly interface.