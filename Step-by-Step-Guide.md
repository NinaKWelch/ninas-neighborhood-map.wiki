## 1. App Location

This Neighborhood Map will focus on what you can do in [Holland Park](https://foursquare.com/v/holland-park/4ac518cef964a52027a620e3), London. 

The selection includes 5 categories and 10 locations:

Museum
* [The Design Museum](https://foursquare.com/v/the-design-museum/57d5606a498e432cab0a7099)
* [Leighton House Museum](https://foursquare.com/v/leighton-house-museum/4bb375872397b713311e38b3)

Food
* [The Belvedere](https://foursquare.com/v/the-belvedere/4ac518d6f964a5202aa820e3)
* [Holland Park Café](https://foursquare.com/v/holland-park-caf%C3%A9/4bc0a94174a9a5939e60d0f6)

Music
* [Opera Holland Park](https://foursquare.com/v/opera-holland-park/4c0d34a7336220a1e65fca77)
* [The Orangery](https://foursquare.com/v/the-orangery/55cc89c5498efae341399c31)

Fun
* [Tortoises with Triangle and Time](https://foursquare.com/v/tortoises-with-triangle-and-time/4c8cf0e7c37a6dcbe279fb7a)
* [Holland Park Playground](https://foursquare.com/v/holland-park-playground/4bd46d6c6798ef3b218e618d)

Garden
* [Kyoto Garden](https://foursquare.com/v/kyoto-garden/4bd46b546f6495212c426dec)
* [Lord Holland's Pond](https://foursquare.com/explore?mode=url&ne=51.50933%2C-0.193141&q=Lord%20Holland%27s%20Pond&sw=51.493969%2C-0.215456)

The locations are shown on **Google Maps** and the location information is provided by **Foursquare**.

## 2. Rapid Prototyping

Starting with the [Google Maps API Overview](https://developers.google.com/maps/documentation/javascript/tutorial), let's create a basic folder structure with the most basic layout required.

```
- neighborhood-map
  - css
    - styles.css
  - img
    - holland-park_kyoto-garden.jpg
  - js
    - scripts.js
  README.md
  index.html
  location-info.html
```

The `index.html` will display the map, select options and a list of the locations.

**NOTE: Google Maps requires and unique API Key.**

Instructions can be found at [Udacity Class for Google Maps](https://classroom.udacity.com/nanodegrees/nd001/parts/c3e7b0d6-ffef-4421-b5fc-6df10fd0a1ae/modules/a2527452-bb9f-431c-bfa7-a20b17992650/lessons/8304370457/concepts/2fb18c4e-5344-43e3-bb98-638a940e8158). 

The coordinates for specific location can be found [here](https://google-developers.appspot.com/maps/documentation/utils/geocoder/).

***
![](http://res.cloudinary.com/ninaw/image/upload/v1533677418/neighborhood_map4_sqg46q.png)
***

```
<!DOCTYPE html>
<html>
  <head>
    <title>Holland Park</title>
    <meta name="viewport" content="initial-scale=1.0">
    <meta charset="utf-8">
    <link rel="stylesheet" href="css/styles.css">
  </head>
  <body>
    <div class="main-nav"><a href="index.html"><h1>Holland Park</h1></a></div>

    <div class="map-container">
      <div id="map"></div>
    </div>

    <div class="filter-options">
      <select>
        <option value="All">All</option>
        <option value="Food">Food</option>
        <option value="Fun">Fun</option>
        <option value="Garden">Garden</option>
        <option value="Museum">Museum</option>
        <option value="Muisc">Music</option>
      </select>
    </div>

    <div class="main-container">
      <div>
        <ul>
          <li>Holland Park Cafe</li>
          <li>Holland Park Playground</li>
          <li><a href="location-info.html">Kyoto Garden</a></li>
          <li>Lord Holland's Pond</li>
          <li>Leighton House Museum</li>
          <li>The Belvedere</li>
          <li>The Design Museum</li>
          <li>The Orangery</li>
          <li>Tortoises with Triangle</li>
          <li>Opera Holland Park</li>
        </ul>
      </div>
    </div>

    <footer>Copyright. All rights reserved.</footer>

    <!-- Javascript -->
    <script src="js/scripts.js"></script>

    <!-- Google Maps API-->
    <script src="https://maps.googleapis.com/maps/api/js?key=AIzaSyBEebNuPToeZlDMcVVggVAxAwc3NTnNB_4&callback=initMap"
    async defer></script>

  </body>
</html>
```

The `location-info.html` page will have an image and a description.

```
<!DOCTYPE html>
<html>
  <head>
    <title>Kyoto Garden</title>
    <meta name="viewport" content="initial-scale=1.0">
    <meta charset="utf-8">
    <link rel="stylesheet" href="css/styles.css">
  </head>
  <body>
    <div class="main-nav"><a href="index.html"><h1>Holland Park</h1></a></div>

    <div>
      <img src="img/holland-park_kyoto-garden.jpg">
      <div class="main-container">
        <h2>Kyoto Garden</h2>

        <p>If the idea of a tranquil Japanese retreat tickles your fancy then try Kyoto Gardens in Holland Park. The idyllic oasis was a gift from the Kyoto Chamber of Commerce, in recognition of the Japan Festival held in London in 1992.</p>
        <p>It is exceptionally maintained with beautiful waterfalls, Bonsai trees and a pond (with a bright orange fish) which really does make you feel like you are away from the city.</p>
      </div>
    </div>

    <footer>Copyright. All rights reserved.</footer>

    <!-- Javascript -->
    <script src="js/scripts.js"></script>

    <!-- Google Maps API-->
    <script src="https://maps.googleapis.com/maps/api/js?key=AIzaSyBEebNuPToeZlDMcVVggVAxAwc3NTnNB_4&callback=initMap"
    async defer></script>

  </body>
</html>
```

The `styles.css` includes a basic layout.

```
/* Optional: Makes the sample page fill the window. */
html, body {
  height: 100%;
  margin: 0;
  padding: 0;
  font-size: 16px;
}

footer,
.filter-options {
  padding: 1em;
  background: #ccc;
}

img {
  width: 100%;
}

h1,
h2 {
  font-size: 1.2em;
  text-align: center;
}

select {
  width: 80%;
  margin-left: 10%;
}

/* Always set the map height explicitly to define the size of the div
 * element that contains the map. */
#map {
  height: 100%;
}

.main-nav {
  height: 35px;
}

.map-container {
  width: 100%;
  height: 300px;
}

.main-container {
 margin: 1em 0.5em;
}
```

And the `scripts.js` has the coordinates and zoom level for the map.

```
//Google Maps

var map;

function initMap() {
	map = new google.maps.Map(document.getElementById('map'), {
		center: {lat: 51.501757, lng: -0.203186},
		zoom: 14
	});
}
```

That's it. Let's see how it looks.

***
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_320/v1533674648/neighborhood_map_2_r9doda.png)
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_320/v1533674654/neighborhood_map_1_yabpxy.png)
***

## 3. Adding Map Markers

Let's test markers by adding a clickable marker for Holland Park with some popup info.

```
function initMap() {
  // The coordinates for Holland Park
  var hollandPark = {lat: 51.501757, lng: -0.203186};

  // The map, centered at Holland Park
  var map = new google.maps.Map(document.getElementById('map'), {
    zoom: 14,
    center: hollandPark
  });

  // The marker, positioned at Holland Park
  var marker = new google.maps.Marker({
    position: hollandPark,
    map: map,
    title: 'Holland Park'
  });

  // Info window popup for when a marker is clicked
  var infoWindow = new google.maps.InfoWindow({
    content: 'Great place for a picnic!'
  });

  // Event listener for a marker being clicked
  marker.addListener('click', function() {
    infoWindow.open(map, marker);
  });
}
```

That works. We need markers for all locations, so let's change the code and create markers and popup info windows for them.

```
//Google Maps

var map;
var markers = [];

function initMap() {
  // Create a new map - only center and zoom are required
  map = new google.maps.Map(document.getElementById('map'), {
    center: {lat: 51.501757, lng: -0.203186},
    zoom: 15
  });

  var locations = [
    {
      title: 'Holland Park Cafe',
      location: {
        lat: 51.502042,
        lng: -0.203067
      }
    },
    {
      title: 'Holland Park Playground',
      location: {
        lat: 51.502208,
        lng: -0.205809
      }
    },
    {
      title: 'Kyoto Garden',
      location: {
        lat: 51.502992,
        lng: -0.20469
      }
    },
      {
      title: 'Lord Holland\'s Pond',
      location: {
        lat: 51.503225,
        lng: -0.203667
      }
    },
      {
      title: 'Leighton House Museum',
      location: {
        lat: 51.49869,
        lng: -0.203021
      }
    },
      {
      title: 'The Belvedere',
      location: {
        lat: 51.501819,
        lng: -0.204205
      }
    },
      {
      title: 'The Design Museum',
      location: {
        lat: 51.499897,
        lng: -0.200244
      }
    },
      {
      title: 'The Orangery',
      location: {
        lat: 51.501679,
        lng: -0.204083
      }
    },
      {
      title: 'Tortoises with Triangle',
      location: {
        lat: 51.503729,
        lng: -0.207339
      }
    },
      {
      title: 'Opera Holland Park',
      location: {
        lat: 51.502433,
        lng: -0.202219
      }
    }
  ];

  var largeInfoWindow = new google.maps.InfoWindow();
  var bounds = new google.maps.LatLngBounds();

  //create markers for the locations array objects
  for (var i = 0; i < locations.length; i++) {
    // Get marker info
    var position = locations[i].location;
    var title = locations[i].title;

    // Create markers
    var marker = new google.maps.Marker({
      map: map,
      position: position,
      title: title,
      animation: google.maps.Animation.DROP,
      id: i
    });

    // Create marker array
    markers.push(marker);

    // Extend teh boundaries of the map for each marker
    bounds.extend(marker.position);

    // Event listener for markers
    marker.addListener('click', function() {
      populateInfoWindow(this, largeInfoWindow);
    });
  }

  // Open info window when marker is clicked
  // Only one window can be open at any time
  function populateInfoWindow(marker, infoWindow) {
    // Check that info window for the marker is not open
    if (infoWindow.marker != marker) {
      infoWindow.marker = marker;
      infoWindow.setContent('<div>' + marker.title + '</div>');
      infoWindow.open(map, marker);
      // Clear marker property in window is closed
      infoWindow.addListener('closeclick', function() {
        infoWindow.setMarker(null);
      });
    }
    map.fitBounds(bounds);
  }
}
```

***
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_320/v1533675679/neighborhood_map_3_lrkfir.png)
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_320/v1533728492/neighborhood_map_4_gorbtx.png)
***

For now, this is enough, but later on we can integrate a street view and images (lesson 7:12).

The [Google Street View Image API](https://developers.google.com/maps/documentation/maps-static/intro) lets you embed a static (non-interactive) Street View panorama or thumbnail into your web page, without the use of JavaScript. 

There are also [API Libraries](https://developers.google.com/maps/documentation/javascript/libraries) to check out.

## 4. Creating React Project

We have a basic layout for the app, but nothing apart form the markers are working. This is a good time to set up a React project with Facebook's [Create React App](https://github.com/facebook/create-react-app). If you haven't used it before, run `npm install -g create-react-app` to install it globally, then:

1. Go to the project root directory on command line terminal and run `create-react-app holland-park`. 

2. Run `cd holland-park` from the document root folder and then `npm start` so start the server.

3. Install dependencies (optional)
* run `npm install react-scripts`

4. Open the `holland-park` folder and remove `App.css` and `flavicon.ico` altogether.

This creates a `holland-park` folder in the root directory. This way we can keep the current files for the time being.

For starters, your `App.js` should look something like this:

```
import React, { Component } from 'react';

class App extends Component {
    render() {
	return (
	    <div className="App">
	    </div>
        );
    }
}

export default App;
```

## 5. Creating Components

To start with, let's create all the components we think we'll need for this project (there may be more later on).
In terms of parent and child components, we could think of this kind of structure:

```
- App.js
    - MapContainer.js
        - Map.js
    - MapFilter.js
        - Places.js
```

Once the components have been created, we can start by: 

1. adding the locations array to `App.js` `state` method. (I've changed the array name to `places` and given it 34 properties: `name`, `id`, `category` and `location`.)
2. Linking the two child components to `App.js`
3. Creating the basic layout for the one page app

```
import React, { Component } from 'react';
import MapContainer from './MapContainer'
import MapFilter from './MapFilter'

class App extends Component {
  state = {
    places: [
      {name: 'Holland Park Cafe', id:'1', category: 'food', location: {lat: 51.502042, lng: -0.203067}},
      {name: 'Holland Park Playground', id:'2', category: 'fun', location: {lat: 51.502208, lng: -0.205809}},
      {name: 'Kyoto Garden', id:'3', category: 'garden', location: {lat: 51.502992, lng: -0.20469}},
      {name: 'Lord Holland\'s Pond', id:'4', category: 'garden', location: {lat: 51.503225, lng: -0.203667}},
      {name: 'Leighton House Museum', id:'5', category: 'museum', location: {lat: 51.49869, lng: -0.203021}},
      {name: 'The Belvedere', id:'6', category: 'food', location: {lat: 51.501819, lng: -0.204205}},
      {name: 'The Design Museum', id:'7', category: 'museum', location: {lat: 51.499897, lng: -0.200244}},
      {name: 'The Orangery', id:'8', category: 'music', location: {lat: 51.501679, lng: -0.204083}},
      {name: 'Tortoises with Triangle', id:'9', category: 'fun', location: {lat: 51.503729, lng: -0.207339}},
      {name: 'Opera Holland Park', id:'10', category: 'music', location: {lat: 51.502433, lng: -0.202219}}
    ]
  }

  render() {
    return (
      <div className="App">
	<header>
	  <h1 className="app-name">Holland Park</h1>
	</header>

	<section>
	  <MapContainer/>
	</section>

	<main>
	  <MapFilter/>
	</main>

	<footer>
	  <p>All Rights Reserved.</p>
	</footer>
      </div>
    );
  }
}

export default App;
```

Next, let's work on the `MapFilter` component.

1. Import `Place` child component 
2. Create basic layout for select options and unordered list for the places

```
import React, { Component } from 'react';
import Place from './Place'

class MapFilter extends Component {
  render() {
    return (
      <div>
	<div className="category-filter">
	  <select className="category-selection">
	    <option value="all">All</option>
	    <option value="food">Food</option>
	    <option value="fun">Fun</option>
            <option value="garden">Garden</option>
	    <option value="museum">Museum</option>
	    <option value="music">Music</option>
	  </select>
	</div>

	<div className="places-list">
	  <ul>
	  </ul>
	</div>
      </div>
    );
  }
}

export default MapFilter;
```

And then the `Place` component.

```
import React, { Component } from 'react';

class Place extends React.Component {
  render() {
    return (
      <li className="places-list-item">
	<h3 className="place-name">{place.name + ', '}
	  <span className="place-category">{place.category}</span>
	</h3>
      </li>
    );
  }
}

export default Place;
```

We can leave the `MapContainer` and `Map` components for later.

## 6. Filtering places

Now that we're set up we can start working on the filter function.

In `App.js` we need to link the `places` array to the `MapFilter` component.

```
...
render() {
  const { places } = this.state

 return (
    ...
    <main>
      <MapFilter places={places}/>
    </main>
    ...
  )
}
```

Then in `MapFilter` we need to pass the information along to `Place` component while mapping the array. Each list item needs an `id`.

```
render() {
  const { places } = this.props

  return (
    <div className="places-list">
      <ul>
	{places.map(place => (<Place place={place} key={place.id}/>))}
      </ul>
    </div>  
  )
}
```

Now we can move to the `Place` component and add `place` as a property to it.

```
render() {
  const { place } = this.props
  ...
}
```

Now we have a list of the places showing. Let's add some styling to make it look better. 


```
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
body {
  font-family: sans-serif;
  font-size: 16px;
}
ul {
	margin: 0;
	padding: 0;
	list-style: none;
}
.category-filter {
	background: #999;
	padding: 20px;
}
.category-selection {
	font-size: 1em;
	border: 1px solid #ccc;
	height: 35px;
	min-width: 100%;
}
.places-list {
	padding: 1em;
	background: #f1f1f1;
}
.places-list-item {
	margin-bottom: 0.5em;
	background: #fff;
	padding: 0.3em;
}
.place-category {
	font-weight: normal;
}
```
***
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_320/v1534000016/neighborhood_map_5_lwynbr.png)
***

Looks better, but it also needs to filter places based on our selection!

Let's go back to `MapFilter` and make this happen.

1. Add a `category` property to the `state` method.
2. Add `category` as the value for `select` element
3. Add an `onChange` method for `select` element that will listen for changes in the selection and then calls upon `changeCategory` function 
4. Add a `changeCategory` function that will set the state of the category to the currently selected category
5. Create a new variable called `showingPlaces`
6. Write an `if` statement that will filter list items based on their category. If all is selected, then all places are shown
7. Map a new array based on the filtered list.

```
class MapFilter extends Component {
  state = {
    category: 'all'
  }

  //set option to selected category
  changeCategory = (category) => {
    this.setState({ category: category })
  }

  render() {
    let showingPlaces

    if (this.state.category && this.state.category !== 'all') {
      showingPlaces = this.props.places.filter(p => p.category === this.state.category)
    } else {
      showingPlaces = this.props.places
    }

    const { category } = this.state

    return (
      <div>
	<div className="category-filter">
	  <select
	    className="category-selection"
	    value={category}
	    onChange={(event) => (this.changeCategory(event.target.value))}>
	    <option value="all">All</option>
	    <option value="food">Food</option>
	    <option value="fun">Fun</option>
	    <option value="garden">Garden</option>
	    <option value="museum">Museum</option>
	    <option value="music">Music</option>
	  </select>
	</div>

        <div className="places-list">
	 <ul>
          {showingPlaces.map(place => (<Place place={place} key={place.id}/>))}
	 </ul>
	</div>
      </div>
    );
  }
}
```

## 7. Fetching info from Foursquare API

I want to use [Foursquare API](https://developer.foursquare.com/docs/api/venues/details) to get information about the places I have chosen. 

To do so, you must be registered as a developer and get a **clientID** and **clientSecret** codes.

Foursquare has [libraries](https://developer.foursquare.com/docs/api/libraries) for different platforms and there is one for [React](https://github.com/foursquare/react-foursquare). I'll be using this library to fetch the information.

To install the library, run `npm install --save react-foursquare`

Then, let's test it by adding some code to `App.js`

1. Add variable for `foursquare`
2. Add the coordinates for Holland Park and a radius - we want to fetch everything within this radius
3. Add a new `items` array for the search results
4. Add a lifecycle event `componentDidMount()` with a promise that sets the state for the new array
5. Render the array on the page

```
const foursquare = require('react-foursquare')({
  clientID: 'clienID_GOES_HERE',
  clientSecret: 'clientSecret_GOES_HERE'
});

const params = {
  "ll": "51.501757, -0.203186",
  "radius": 350
};

class App extends Component {
  state = {
    ...
    items: []
  }

  componentDidMount() {
    foursquare.venues.getVenues(params)
    .then(res=> {
      this.setState({ items: res.response.venues });
    });
  }

  render() {
    return (
      <div className="App">
        ...
  	<div>
	  { this.state.items.map(item=> { return <div key={item.id}>{item.name}</div>}) }
	 </div>
        ...    
      </div>
    )
  }
}
```
This worked and we have a list of all the items showing, what a relief!

***
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_320/v1534022134/neighborhood_map_6_culapd.png)
***

To build the places list using the FourSquare API, let's keep what we have built before and add couple more components instead: `MapFilterFS.js` and `PlaceFS.js`.

We'll use `items` as the places array form FourSquare.

First, let's import `MapFilterFS.js` to `App.js`.

```
...
import MapFilterFS from './MapFilterFS';

class App extends Component {
  ...
  render() {
    const { places, items } = this.state
    
    return (
       ...
       <div>
	 <MapFilterFS items={items} updatePlaces={this.updatePlaces}/>
       </div>
       ...
    )
  }
}
```

Then, let's build the `MapFilterFS.js` component.

```
import React, { Component } from 'react';
import PlaceFS from './PlaceFS';

class MapFilterFS extends React.Component {
  render() {
    const { items } = this.props

    return (
      <div className="places-list">
	<ul>
	  {items.map(item => (<PlaceFS item={item} key={item.id}/>))}
	</ul>
      </div>
    );
  }
}
export default MapFilterFS;
```

Lastly, let's build `PlaceFS.js` component.

The information we want to fetch form the API are **place name**, **category** and **category icon**. Guidance how to get details of the venues can be found [here](https://developer.foursquare.com/docs/api/venues/details).

```
import React, { Component } from 'react';

class PlaceFS extends React.Component {
  render() {
    const { item } = this.props
    
    const style = {
      backgroundImage: `url(${item.categories[0].icon.prefix + '44' +  item.categories[0].icon.suffix})`,
	height: 44,
	width: 44
      }

    return (
      <li className="places-list-item flex-container">
	<div className="places-list-img" style={style}></div>
	<div className="places-list-info">
	  <h3 className="place-name">{item.name}</h3>
	  <p className="place-category">{item.categories[0].name}</p>
	</div>
      </li>
    );
  }
}

export default PlaceFS;
```

To see the icon, we need to add a background color as the icons are white. We also want to see the icon on one side and the text on the other, so flex box will work well here. Let's add some CSS to `index.css`.

```
.flex-container {
    display: flex;
    flex-wrap: wrap;
}
.places-list-img {
    background: #ccc;
}
.places-list-info {
    margin-left: 1em;
}
.place-name {
    font-size: 1em;
    padding: 0.3em 0;
}
.place-category {
    font-size: 0.85em;
}
```

Now we can see a pretty nice list of places.

***
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_320/v1534109061/neighborhood_map_7_ncorzq.png)
***

## 8. Filtering places with FourSquare API 

Now we need to filter these place as we did with the `places` array. FourSquare API allows you to [filter places by different categories](https://developer.foursquare.com/docs/api/venues/categories). I have chosen 5 categories and named them art, food, garden, museum & sport. Each category has a `categoryId` that we can use for filtering.

Because the information is coming form the API, we need an update method to process changes in category. In order to do this we have to add an update function to `App.js` and change things around a bit.

1. Create a new `updatePlaces()` function with `category` as an argument
2. Move everything from `componentDidMount()` into the new function and call it form there
3. Move `params` object inside `updatePlaces()` function and add `categoryId` property with `category` as it's value
4. Pass the function to `MapFilterFS`

```
componentDidMount() {
  this.updatePlaces();
}

updatePlaces = (category) => {
  let params = {
    "ll": "51.501757,-0.203186",
    "radius": 350,
    "categoryId": category
  };

  foursquare.venues.getVenues(params)
    .then(res => {
      this.setState({ items: res.response.venues });
  });
}

render() {
  ...
  return (
    ...
    <div>
      <MapFilterFS items={items} updatePlaces={this.updatePlaces}/>
    </div>
    ...
  )
}
```

Then, open  `MapFilterFS` and add the filter

1. Add a `state` object with `category` property with value of an empty string
2. Create variables for `categoryId`'s (has to be a string with no spaces between)
3. Create a filter
4. Add `value` property and `onChange` method to `select` element
5. Use variables as the `value` property for `option` elements
6. Add `changeCategory()` function
7. Pass the current category value to `updatePlaces()` function

```
class MapFilterFS extends React.Component {
  state = {
    category: ''
  }

  //set category state to currently selected category
  changeCategory = (category) => {
    this.setState({ category: category })
    this.props.updatePlaces(category)
  }

  render() {

  //Categories
  const all = "4bf58dd8d48988d1f2931735,4d4b7105d754a06374d81259,4f4528bc4b90abdf24c9de85,4bf58dd8d48988d15a941735,4bf58dd8d48988d181941735";
  const art = "4bf58dd8d48988d1f2931735";
  const sport = "4f4528bc4b90abdf24c9de85";
  const garden = "4bf58dd8d48988d15a941735";
  const museum = "4bf58dd8d48988d181941735";
  const food = "4d4b7105d754a06374d81259";

  const { category } = this.state
  const { items } = this.props

    return (
      <div>
	<div className="category-filter">
	  <select className="category-selection"
	    value={category}
	    onChange={(event) => (
	    this.changeCategory(event.target.value)
	  )}>
	    <option value={all}>All</option>
	    <option value={art}>Art Venues</option>
	    <option value={food}>Cafes & Restaurants</option>
	    <option value={garden}>Gardens</option>
	    <option value={museum}>Museums</option>
	    <option value={sport}>Sports</option>
	  </select>
	</div>
	...
      </div>
    );
  }
}
```

Now we get to select places based on `categoryId`.

***
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_320/v1534112967/neighborhood_map_8_usz2hd.png)
***

The only problem is, the initial selection is much wider. To fix this, let's create allCategories` variable in `App.js` and pass that as an argument for `updatePlaces()` function inside `componentDidMount()`

```
const allCategories = "4bf58dd8d48988d1f2931735,4d4b7105d754a06374d81259,4f4528bc4b90abdf24c9de85,4bf58dd8d48988d15a941735,4bf58dd8d48988d181941735";

class App extends Component {
 ...
  componentDidMount() {
    this.updatePlaces(allCategories);
  }
  ...
}
```

Now, only our chosen categories are listed.

## 9. Fetching info from Google Maps API

I want to use [Google Maps Javascript API](https://developers.google.com/maps/documentation/javascript/tutorial) to create the map with some markers and popup info. 

To do so, you must be registered as a developer and get an **api key** for displaying the map.

As with Foursquare, I will be using a component form the [NPM](https://www.npmjs.com/) library called [Google Maps React](https://github.com/fullstackreact/google-maps-react) to fetch the information.

To install the library, run `npm install --save google-maps-react`

Then, let's test it by adding some code to `App.js`

1. Open `MapContainer` component and import `Map` and `GoogleApiWrapper` components
2. Add `Map` component inside `return` method for the google map itself with some heigh, zoom, center and style properties. The map has the same height as it's container.
3. Add the `apiKey`

```
import React, { Component } from 'react';
import { Map, GoogleApiWrapper } from 'google-maps-react';

class MapContainer extends React.Component {
  render() {

  const style = {
    height: 350
  }

    return (
      <div className="map-container">
	<Map google={this.props.google} 
             zoom={15}
	     style={style}
             initialCenter={{
		lat: 51.501757,
		lng: -0.203186
	     }}
        />
      </div>
    );
  }
}

export default GoogleApiWrapper({
  apiKey: ('AIzaSyBEebNuPToeZlDMcVVggVAxAwc3NTnNB_4')
})(MapContainer);
```

The map container needs to have the same height as the map, so let's add this to `index.css` 

```
.map-container {
  height: 350px;
  background: #ccc;
}
```
Now we can see the map and it is centred on **Holland park**.

***
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_320/v1534176577/neighborhood_map_9_lfaleu.png)
***

However, the map disables the drop down selection, because the height of the map container div set to position `absolute` and height of `100%` in `index.js` line 121 of the `google-maps-react` node module and that is overlapping the filter element so it doesn't work. To fix this, we need to give the parent `section` element a `relative` position.

```
section {
  position: relative;
}
```

## 10. Adding Markers and Info Windows

The Google Maps React comes with ready made components for markers and info windows. Let's include them in the import to `MapContainer` component.

```
import { Map, InfoWindow, Marker, GoogleApiWrapper } from 'google-maps-react';
```

Next, we need to add a `state` to the InfoWindow, Marker and what will be shown, when a marker is clicked.

```
class MapContainer extends React.Component {
 state = {
    showingInfoWindow: false,
    activeMarker: {},
    selectedPlace: {}
  }
  ...
}
```

Then we need a function to handle the click on the marker and set the state.

```
onMarkerClick = (props, marker, e) => {
  this.setState({
    selectedPlace: props,
    activeMarker: marker,
    showingInfoWindow: true
  });
}
```

Let's also add a variable for the coordinates inside the `render` function.

```
const pos = {lat: 51.501757, lng: -0.203186}
``` 

Lastly, let's add the `Marker` and `InfoWindow` components as children to the `Map` component.

```
<Map google={this.props.google} ... >
  <Marker onClick={this.onMarkerClick}
          name={'Holland Park'}
	  address={'Ilchester Place'}
	  position={pos}
  />

  <InfoWindow marker={this.state.activeMarker}
	      visible={this.state.showingInfoWindow}>
    <div>
      <h4>{this.state.selectedPlace.name}</h4>
      <p>{this.state.selectedPlace.address}</p>
    </div>
  </InfoWindow>
</Map>
```

Here we have it. There is a marker and a popup when we click it!

***
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_320/v1534184085/neighborhood_map_10_zflhah.png)
***

If only it was that simple! 

Next, let's try to fetch this information from the `items` array.

First, we need to add the array to `MapContainer` in `App.js`.

```
<section>
  <MapContainer items={items} />
</section>
```

Now that it is available to use, we need to map items in `MapContainer` so that each one has it's own marker and popup window. Each component must be mapped separately and each place needs to have an unique key. 

```
class MapContainer extends React.Component {
  ...

  render() {
    ...
    const style = {
      height: 350
    }
    
    const { items, google } = this.props
  
    return (
      <div className="map-container">
        <div id="map">
	  <Map  google={google}
		zoom={15}
		style={style}
		initialCenter={{lat: 51.501757,lng: -0.203186}}>

            {items.map(item => (
	      <Marker key={item.id}
		      onClick={this.onMarkerClick}
		      name={item.name}
		      category={item.categories[0].name}
		      position={{lat: item.location.lat, lng: item.location.lng}}/>
            ))}

	    <InfoWindow marker={this.state.activeMarker}
			visible={this.state.showingInfoWindow}>
	      <div>
	        <h4>{this.state.selectedPlace.name}</h4>
	        <p>{this.state.selectedPlace.category}</p>
	      </div>
            </InfoWindow>	    
          </Map>
       </div>
    </div>
  ...
);
```

All markers are showing and a popup works, but if items are filtered, the popup window stays.

To fix this, let's add a lifecycle event above the `render` method that will clear the pop up when items change.

```
componentWillReceiveProps() {
  this.setState({
    showingInfoWindow: false
  });
}
```

***
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_320/v1534192852/neighborhood_map_11_qki1a8.png)
***

## 11. Redefining Locations

At the moment the initial location selection is wider than what I have specified in the `all` variable. Before fixing this, I would like to redefine the location filters, so they only show places that are somehow related to the park itself (apart form the museums).

Looking at the list, the museums and gardens are ok, but for the other options, I would like to limit them to these FourSquare categories:

For sports, I would only like 
* tennis courts (4e39a956bd410d7aed40cbc3)
* outdoor gyms (58daa1558bbb0b01f18ec203)
* cycle hires (4e4c9077bd41f78e849722f9)
* playgrounds (4bf58dd8d48988d1e7941735)

For arts and music, I would only like 
* opera houses (4bf58dd8d48988d136941735)
* art galleries (4bf58dd8d48988d1e2931735)

For Restaurants and cafes only 
* restaurants (4bf58dd8d48988d1c4941735)
* cafes (4bf58dd8d48988d16d941735)

These changes need to be made to the category variables in `MapFilterFS`.

To limit what is shown initially:

1. Add `allCategories` variable to `App.js`. 
2. Add `allCategories` as an argument to `updatePlaces` function in `componentDidMount()` lifecycle event

```
const allCategories = "4bf58dd8d48988d136941735,4bf58dd8d48988d1e2931735,4e39a956bd410d7aed40cbc3,58daa1558bbb0b01f18ec203,4e4c9077bd41f78e849722f9,4bf58dd8d48988d1e7941735,4bf58dd8d48988d15a941735,4bf58dd8d48988d181941735,4bf58dd8d48988d1c4941735,4bf58dd8d48988d16d941735";

class App extends Component {
  ...
  componentDidMount() {
    this.updatePlaces(allCategories);
  }
  ...
}
```

Now, when the app loads, we only see places in the categories we have chosen. 

## 12. Highlighting the active marker

When one of the places on the list is clicked, we would like the corresponding marker to change color.

At the moment, none of the list items are clickable. Let's add an `onClick` method to the list items in `PlaceFC.js`.

```
<li className="places-list-item flex-container" onClick={this.showInfo}></li>
```

Next, we need the `showInfo` function to define, which marker we want to activate. We'll use the `item.location` method as this is the required parameter for making queries via the API. 

```
showInfo = (event) => {
  event.target = this.props.item.location
}
```

Next we need to go to `App.js`, which is the parent component for the list of places and the map. 

1. The query will need a state method, because it will changed based on our selection. This will be an empty array.
2. We'll need a function to fetch the information form the API based on the location of the query and we only want one result.
3. We need to pass the new state to the `MapContainer`
4. We need to pass the function to `PlaceFS.js`

```
class App extends Component {
  state = {
    items: [],
    activeItem: []
  }
  ...
  showInfoOnMap = (query) => {
    let params = {
      "ll": query.lat + ',' + query.lng,
      "limit": 1
  };
  foursquare.venues.getVenues(params)
    .then(res => {
      this.setState({ activeItem: res.response.venues });
    });
  }  

  render() {
    const { items, activeItem } = this.state
    return (
      ...
      <section>
	<MapContainer items={items} activeItem={activeItem}/>
      </section>
      <main>
	<MapFilterFS items={items} updatePlaces={this.updatePlaces} showInfoOnMap={this.showInfoOnMap}/>
      </main>
      ...
    );
  }
}
```

Then we need to go back to `Place.js` and add pass our query as the argument for `showInfoOnMap` function.

First, we need to pass the function via `MapFilterFS.js`. 

```
<ul>
  {items.map(item => (<PlaceFS item={item} key={item.id} showInfoOnMap={this.props.showInfoOnMap}/>))}
</ul>
```

Then add it to `showInfo` function is `PlaceFs.js` with the place location as the argument.

```
showInfo = (event) => {
  event.target = this.props.item.location
  this.props.showInfoOnMap(event.target)
}
```

Now that the query is set up and working, we need to place the `activeItem` array on the map in `MapContainer`.
To make it different form the rest of the markers, we'll use another color marker from. the Google Maps API library. The marker will sit on top of the existing marker for now.

```
render() {
  ...
  const { items, activeItem, google } = this.props
  ...
  return (
    ...
      <Map ...>
        {items.map(item ...)}
        {activeItem.map(item => (
          <Marker key={item.id}
	          name={item.name}
		  category={item.categories[0].name}
		  position={{lat: item.location.lat, lng: item.location.lng}}
		  icon={'http://maps.google.com/mapfiles/ms/micons/pink-dot.png'}
	  />
	))}
        ...
      </Map>
    ...
  )
}
```

Done! If you click on any of the list items, a different color marker will pop up in the right location, but (always a but!) it won't clear when you change the filter.

To fix this, we need to add a lifecycle event to `App.js`. 

```
componentDidUpdate(prevProps, prevState) {
  if (prevState.items !== this.state.items) {
    this.setState({ activeItem: [] });
  }
}
```
Now, when the component updates, the activeItem array is cleared and the marker disappears.

## 12. Highlighting a clicked marker

We can also use the `activeItem` array to highlight the marker when it is clicked. 

First, let's pass the `showInfoOnMap` function to `MapContainer` in `App.js`

```
<section>
  <MapContainer items={items} activeItem={activeItem} showInfoOnMap={this.showInfoOnMap}/>
</section>
```

Then, we add `showInfoOnMap` to the `onMarkerClick` function with the position as the argument.

```
onMarkerClick = (props, marker, event) => {
  event.target = props.position;
  this.props.showInfoOnMap(event.target);
  ...
}
```




***

## TODO

* Check out stateless components in the end to see if some of the components can be stateless
State Management (lesson 3 part 3)

## Location info

* [Holland Park Cafe](https://google-developers.appspot.com/maps/documentation/utils/geocoder/#place_id%3DChIJh6WuBu8PdkgRiHHnTQF9sA0)
* [Holland Park Playground](https://google-developers.appspot.com/maps/documentation/utils/geocoder/#place_id%3DChIJhTlW0ugPdkgRf66rhItdrIk)
* [Kyoto Garden](https://google-developers.appspot.com/maps/documentation/utils/geocoder/#place_id%3DChIJj-aPR-8PdkgR3Q6dwHqMD5w)
* [Lord Holland's Pond](https://google-developers.appspot.com/maps/documentation/utils/geocoder/#q%3DLord%2520Holland%2527s%2520Pond)
* [Leighton House Museum](https://google-developers.appspot.com/maps/documentation/utils/geocoder/#q%3DLeighton%2520House%2520Museum)
* [The Belvedere](https://google-developers.appspot.com/maps/documentation/utils/geocoder/#q%3DThe%2520Belvedere%252C%2520holland%2520park%252C%2520london)
* [The Design Museum](https://google-developers.appspot.com/maps/documentation/utils/geocoder/#q%3DThe%2520Design%2520Museum%252C%2520holland%2520park%252C%2520london)
* [The Orangery](https://google-developers.appspot.com/maps/documentation/utils/geocoder/#q%3DThe%2520Orangery%252C%2520holland%2520park%252C%2520london)
* [Tortoises with Triangle](https://google-developers.appspot.com/maps/documentation/utils/geocoder/#q%3DTortoises%2520with%2520Triangle%2520holland%2520park%252C%2520london)
* [Opera Holland Park](https://google-developers.appspot.com/maps/documentation/utils/geocoder/#q%3DOpera%2520Holland%2520Park%252C%2520holland%2520park%252C%2520london)

## React Modules

To install run `npm install --save module-name`

* [PropTypes](https://reactjs.org/docs/typechecking-with-proptypes.html)
* [Escape String RegExp](https://www.npmjs.com/package/escape-string-regexp)
* [Sort By](https://www.npmjs.com/package/sort-by)


## Resources

* [Holland Park Info](https://www.rbkc.gov.uk/leisure-and-culture/parks/holland-park)
* [style idea](http://toworkorplay.com/play/social-life/live-london/londons-best-picnic-spots/)

## Links

* [How to Write a Google Maps React Component](https://www.fullstackreact.com/articles/how-to-write-a-google-maps-react-component/)
* [Facebook Create React Tutorial](https://github.com/facebook/create-react-app/blob/master/packages/react-scripts/template/README.md)
* [Functional Components vs. Stateless ](https://tylermcginnis.com/functional-components-vs-stateless-functional-components-vs-stateless-components/)
* [Fetching API Data with React.JS](https://blog.hellojs.org/fetching-api-data-with-react-js-460fe8bbf8f2)
* [How to fetch data in React](https://www.robinwieruch.de/react-fetching-data/)
* [Changing Color of New Google Markers](https://stackoverflow.com/questions/22154188/changing-color-of-new-google-markers-google-js-api-v3)
