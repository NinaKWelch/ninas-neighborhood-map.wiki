## 1. Project Structure

Draw a diagram of what your completed application might look like. You may need to draw out a couple of different versions, depending on the behaviour you’re trying to implement.

The goal of this project is for you to find solutions to challenging problems and implement them in your project code. If you use resources like StackOverflow answers, blogs or articles, be sure to cite them with comments in your code.

## 2. Components

Break your diagram into a structure of React components. What parts of the application seem to make sense as components? How small should your components be?

## 3. Code

Build one thing at a time. Pick a component to start with, and build it. Make sure it works, then build the next one.

First, make it work. Then make it better. Don’t worry too much about writing perfect code the first time. Your first goal is to get each piece of your project functioning. Once you’ve done that, you can start to focus on improving the code quality and making sure that everything works well together.

## 4. API Integration

Research a few candidates for third-party API integrations and decide which one makes the most sense for your project.

Obtain developer credentials for Google Maps (and your chosen API, if required).

Before you start building your application, test the API and build a basic Google Map. You’ll want to make sure you understand how to query your chosen API and to successfully receive JSON data from the response. 

You’ll also want to make sure that you understand how the Google Maps JavaScript API works and be able to initialise a map and add map markers to it without using React.

## 5. Using Google Maps with React

The last step before you start building will be to research how you can use Google Maps in a React project. There is no one right way to do this. There are several approaches that will work. As a professional web developer, you will often be asked to solve a problem that requires finding a solution on your own.

## 6. Asynchronicity and Error Handling

All data APIs used in the project should load asynchronously and errors should be handled gracefully. In case of error (e.g. in a situation where a third party API does not return the expected result) we expect your webpage to do one of the following:

- A message is displayed notifying the user that the data can't be loaded
- There are no negative repercussions to the UI.

Note: You should handle errors if the browser has trouble initially reaching the 3rd-party site as well. For example, consider a user using your Neighborhood Map, but her firewall prevents her from accessing the Instagram servers.

***
**BART Locations in San Francisco**

![](https://d17h27t6h515a5.cloudfront.net/topher/2017/December/5a382dcb_nm1/nm1.png)

**Clicking on a marker should show more info about the location**

![](https://d17h27t6h515a5.cloudfront.net/topher/2017/December/5a382df4_nm2/nm2.png)

**Clicking on a name in the list should show info in the associated marker**

![](https://d17h27t6h515a5.cloudfront.net/topher/2017/December/5a382e1b_nm3/nm3.png)

**The list of locations should be filterable with text input or drop down menu. FIltering the lsit also filters the map markers.**
***

## 7. Steps

A) Write code required to add a full-screen map to your page using the Google Maps API. 

For sake of efficiency, the map API should be called only once.

You will need to get a Google Maps API key, and include it as the value of the key parameter when loading the Google Maps API. You may have some initial concerns with placing your API key directly within your JavaScript source files, but rest assured this is perfectly safe. Google has security measures in place to ensure your key is not abused. It is not technically possible to make anything secret on the client-side.

B) Write code required to display map markers identifying at least 5 locations that you are interested in within this neighborhood. Your app should display those locations by default when the page is loaded.

C) Implement a list view of the set of locations defined in step 5 (?).

E) Provide a filter option that uses an input field to filter both the list view and the map markers displayed by default on load. The list view and the markers should update accordingly in real time. Providing a search function through a third-party API is not enough to meet specifications. This filter can be a text input or a dropdown menu.

F) Add functionality using third-party APIs to provide information when a map marker or list view entry is clicked (ex: Yelp reviews, Wikipedia, Flickr images, etc). Note that StreetView and Places don't count as an additional 3rd party API because they are libraries included in the Google Maps API. If you need a refresher on making AJAX requests to third-party servers, check out our Intro to AJAX course. Please provide attribution to the data sources/APIs you use. For example if you are using Foursquare, indicate somewhere in your interface and in your README that you used Foursquare's API.

G) The app's interface should be intuitive to use. For example, the input text area to filter locations should be easy to locate. It should be easy to understand what set of locations is being filtered. Selecting a location via list item or map marker should cause the map marker to bounce or in some other way animate to indicate that the location has been selected and associated info window should open above the map marker with additional information.

## 8. Get support

[https://fend.slack.com/](https://fend.slack.com/)
