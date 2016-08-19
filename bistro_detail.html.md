<!DOCTYPE html>
<html>

	<head>
		<meta charset="utf-8" />
		<title>Goingeat</title>

		<!-- bootstrap.css v3.3.6 -->
		<link rel="stylesheet" href="./css/lib/bootstrap/css/bootstrap.min.css">

		<!-- masonry.css v1.0.0 -->
		<link rel="stylesheet" type="text/css" href="css/masonry.css" />

		<link rel="stylesheet" type="text/css" href="css/imagesLoaded.css" />
		
		<link rel="stylesheet" type="text/css" href="css/lib/ion.rangeSlider/css/ion.rangeSlider.css"/>
		
		<link rel="stylesheet" type="text/css" href="css/lib/ion.rangeSlider/css/ion.rangeSlider.skinHTML5.css" />

		<link rel="stylesheet" type="text/css" href="css/lib/datetimepicker/jquery.datetimepicker.css"/>

		<!--map css-->
		<link rel="stylesheet" href="/maps/documentation/javascript/demos/demos.css">

		<!--isotope.css v1.0.0-->
		<!--<link rel="stylesheet" type="text/css" href="css/isotope.css" />-->

		<!-- main.css v1.0.0 -->
		<link rel="stylesheet" href="./css/main.css">

		<!--jquery v2.2.4-->
		<script src="./js/lib/jquery/jquery-2.2.4.min.js" type="text/javascript" charset="utf-8"></script>

		<!--jquery-migrate v1.4.1-->
		<script src="./js/lib/jquery/jquery-migrate-1.4.1.min.js" type="text/javascript" charset="utf-8"></script>

		<!-- bootstrap.js v3.3.6 -->
		<script src="./js/lib/bootstrap/bootstrap.min.js" type="text/javascript" charset="utf-8"></script>

		<!--tweenmax v1.18.5-->
		<script src="./js/lib/TweenMax/TweenMax.min.js" type="text/javascript" charset="utf-8"></script>

		<!--jquery.placeholder v2.3.1-->
		<script src="./js/lib/jquery.placeholder/jquery.placeholder.min.js" type="text/javascript" charset="utf-8"></script>

		<!--masonry v4.0.0-->
		<script src="./js/lib/masonry/masonry.pkgd.min.js" type="text/javascript" charset="utf-8"></script>

		<!--isotope v3.0.1-->
		<script src="./js/lib/isotope/isotope.pkgd.min.js" type="text/javascript" charset="utf-8"></script>

		<!--imagesLoaded v4.1.0-->
		<script src="./js/lib/imagesloaded/imagesloaded.pkgd.min.js" type="text/javascript" charset="utf-8"></script>
		
		<script src="./js/lib/ion-rangeSlider/ion.rangeSlider.min.js" type="text/javascript" charset="utf-8"></script>

		<script src="./js/lib/datetimepicker/jquery.datetimepicker.full.min.js" type="text/javascript" charset="utf-8"></script>
		
		<!--map api-->
		<script src="https://maps.googleapis.com/maps/api/js?key=AIzaSyBDiyWDIUlw5bH0L2Dj5Buzz1vOSV8NR2M&callback=initMap" async defer></script>

		<!--main.js v1.0.0-->
		<script src="./js/main.js" type="text/javascript" charset="utf-8"></script>

		<!--map.js v1.0.0-->
		<script src="./js/map.js" type="text/javascript" charset="utf-8"></script>

		<script src="./js/bistro.js" type="text/javascript" charset="utf-8"></script>
		
	</head>

	<body>
		<div class="form-group">
			<div id="carousel-example-generic" class="carousel slide" data-ride="carousel">
				<!-- Indicators -->
				<ol class="carousel-indicators">
					<li data-target="#carousel-example-generic" data-slide-to="0" class="active"></li>
					<li data-target="#carousel-example-generic" data-slide-to="1"></li>
					<li data-target="#carousel-example-generic" data-slide-to="2"></li>
				</ol>

				<!-- Wrapper for slides -->
				<div class="carousel-inner" role="listbox">
					<div class="item active">
						<img src="https://s3-us-west-2.amazonaws.com/s.cdpn.io/82/orange-tree.jpg" alt="...">
						<div class="carousel-caption">
							...
						</div>
					</div>
					<div class="item">
						<img src="https://s3-us-west-2.amazonaws.com/s.cdpn.io/82/submerged.jpg" alt="...">
						<div class="carousel-caption">
							...
						</div>
					</div>
					...
				</div>

				<!-- Controls -->
				<a class="left carousel-control" href="#carousel-example-generic" role="button" data-slide="prev">
					<span class="glyphicon glyphicon-chevron-left" aria-hidden="true"></span>
					<span class="sr-only">Previous</span>
				</a>
				<a class="right carousel-control" href="#carousel-example-generic" role="button" data-slide="next">
					<span class="glyphicon glyphicon-chevron-right" aria-hidden="true"></span>
					<span class="sr-only">Next</span>
				</a>
			</div>
		</div>
		
		<div class="form-group">
			<div class="row">
				<div class="col-xs-1 col-sm-1 col-xs-offset-1"></div>

				<div class="col-xs-2 col-sm-2 text-center">
					<img alt="140x140" class="img-circle" src="data:image/svg+xml;base64,PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0iVVRGLTgiIHN0YW5kYWxvbmU9InllcyI/PjxzdmcgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIiB3aWR0aD0iMTQwIiBoZWlnaHQ9IjE0MCIgdmlld0JveD0iMCAwIDE0MCAxNDAiIHByZXNlcnZlQXNwZWN0UmF0aW89Im5vbmUiPjwhLS0KU291cmNlIFVSTDogaG9sZGVyLmpzLzE0MHgxNDAKQ3JlYXRlZCB3aXRoIEhvbGRlci5qcyAyLjYuMC4KTGVhcm4gbW9yZSBhdCBodHRwOi8vaG9sZGVyanMuY29tCihjKSAyMDEyLTIwMTUgSXZhbiBNYWxvcGluc2t5IC0gaHR0cDovL2ltc2t5LmNvCi0tPjxkZWZzPjxzdHlsZSB0eXBlPSJ0ZXh0L2NzcyI+PCFbQ0RBVEFbI2hvbGRlcl8xNTZhMjNiZDhlNyB0ZXh0IHsgZmlsbDojQUFBQUFBO2ZvbnQtd2VpZ2h0OmJvbGQ7Zm9udC1mYW1pbHk6QXJpYWwsIEhlbHZldGljYSwgT3BlbiBTYW5zLCBzYW5zLXNlcmlmLCBtb25vc3BhY2U7Zm9udC1zaXplOjEwcHQgfSBdXT48L3N0eWxlPjwvZGVmcz48ZyBpZD0iaG9sZGVyXzE1NmEyM2JkOGU3Ij48cmVjdCB3aWR0aD0iMTQwIiBoZWlnaHQ9IjE0MCIgZmlsbD0iI0VFRUVFRSIvPjxnPjx0ZXh0IHg9IjQ1LjUiIHk9Ijc0LjUiPjE0MHgxNDA8L3RleHQ+PC9nPjwvZz48L3N2Zz4=">
					<div class="host_name">spencerchang</div>
				</div>
				
				<div class="col-xs-6 col-sm-6">
					<h2 class="host_title">Share the moment with locals / Mixed Dorms at Waya</h2>
					<div class="host_info">
						<span>札幌市, 北海道, 日本</span>
						<span>rank</span>
						<span>rank_detail</span>
					</div>
					<div class="form-group">
						<div class="host_icon">
						<span>1</span>
						<span>2</span>
						<span>3</span>
					</div>
					</div>
					
				</div>
			</div>
			
			
		</div>
		
	</body>

</html>