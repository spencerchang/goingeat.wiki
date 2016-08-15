function initMap() {
	var myLatLng = {
		lat: -25.363,
		lng: 131.044
	};

	// Create a map object and specify the DOM element for display.
	var map = new google.maps.Map(document.getElementById('map'), {
		center: myLatLng,
		scrollwheel: false,
		zoom: 4
	});

	// Create a marker and set its position.
	var marker = new google.maps.Marker({
		map: map,
		position: myLatLng,
		title: 'food!',
		icon:'./img/food.png'
	});
}

//function initMap() {
//	var myLatLng = {
//		lat: -25.363,
//		lng: 131.044
//	};
//	
//var map = new google.maps.Map(document.getElementById('map'), {
//  zoom: 8,
//  center: myLatLng
//});
//var geocoder = new google.maps.Geocoder();
//
//document.getElementById('submit').addEventListener('click', function() {
//  geocodeAddress(geocoder, map);
//});
//}

function geocodeAddress(geocoder, resultsMap) {
  var address = document.getElementById('address').value;
  geocoder.geocode({'address': address}, function(results, status) {
    if (status === google.maps.GeocoderStatus.OK) {
      resultsMap.setCenter(results[0].geometry.location);
      var marker = new google.maps.Marker({
        map: resultsMap,
        position: results[0].geometry.location
      });
    } else {
      alert('Geocode was not successful for the following reason: ' + status);
    }
  });
}