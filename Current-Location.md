# User Guide -> Current Location

### 1-Purpose of the page
The Current Location page's purpose is to display the user's current location details as well as the user's current location weather

### 2-Page Structure 
The 'Current Location' page is structured as follows:
* Card displaying the user's current location details -> lat, long, date, time, city
* Card displaying the user's current location weather -> location, weather icon, temperature, weather description, temperature feels like, high temperature, low temperature, pressure, humidity
* Search Current Location Button
* Clear Current Location Button
* Back button at the top of the page

### 3-Functionality 
* Card displaying the current location details is updated every time the page is loaded
* Card displaying current location weather is only visible if the user has set a current location
* Card displaying current location weather is updated every time the user changes the current location, but page must be reloaded to see the updated card
* If the Search Current Location Button is clicked it opens the search page
* If the Clear Current Location Button is clicked the weather data for the current location is cleared and the current location weather card is not displayed. The current location weather card on the home page is also cleared
* If the back button is clicked the user is brought back to the home page 