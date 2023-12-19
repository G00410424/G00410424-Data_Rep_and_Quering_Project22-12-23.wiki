Overview
Welcome to the Travel Diary App! This application allows you to manage your travel experiences, add new trips, edit existing ones, and view a list of all your trips. The app is built using React.js for the frontend and Node.js with Express for the backend. MongoDB is used as the database to store trip information.

Table of Contents

1. Getting Started
* Prerequisites
Installation
2. Usage
* Home Page
* Add a Trip
* View Trips
* Edit a Trip

Getting Started
Prerequisites
* Node.js and npm installed on your machine.
* MongoDB installed and running.

Installation
1. Clone the repository to your local machine:

git clone https://github.com/your-username/travel-diary-app.git

2. Change into the project directory:

cd travel-diary-app

3. Install dependencies for both the client and server:


cd client
npm install

cd ../server
npm install

4. Start the development servers:

# In the client directory
npm start

# In the server directory
npm start

5. Open your browser and navigate to http://localhost:3000 to use the app.

Usage
Home Page
The home page displays a welcome message and a grid of images representing your trips. Each image is a link to the Wikipedia page of the corresponding location.

Add a Trip
1. Click on the "Add Trip" link in the navigation bar.
2. Fill out the form with the details of your new trip (Location, Cover Image URL, Description, Date).
3. Click the "Add Trip" button to submit the form.

View Trips
1. Click on the "Check Trips" link in the navigation bar.
2. Browse the list of your trips, each displayed as a card.
3. Use the search bar to filter trips by location.

Edit a Trip
1. Click on the "Edit" button on the card of the trip you want to edit.
2. Modify the trip details in the form.
3. Click the "Edit Trip" button to save the changes.
