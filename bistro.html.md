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
			<div class="row">
				<div class="col-xs-1 col-sm-1 col-xs-offset-1 col-sm-offset-1 text-center">
					<label for="exampleInputEmail1">日期</label>
				</div>

				<div class="col-xs-3 col-sm-3 text-center">
					<input type="text" class="form-control datepicker" placeholder="日期-起">
				</div>

				<div class="col-xs-3 col-sm-3 text-center">
					<input type="text" class="form-control datepicker" placeholder="日期-迄">
				</div>

				<div class="col-xs-3 col-sm-3 text-center">
					<select class="form-control">
						<option value="0">人數選擇</option>
						<option>1</option>
						<option>2</option>
						<option>3</option>
						<option>4</option>
						<option>5</option>
					</select>
				</div>
			</div>
		</div>

		<div class="form-group">
			<div class="row">
				<div class="col-xs-1 col-sm-1 col-xs-offset-1 col-sm-offset-1 text-center">
					<label for="exampleInputEmail1">餐點選擇</label>
				</div>

				<div class="col-xs-9 col-sm-9 text-center">
					<select class="form-control">
						<option value="0">選喜歡的菜色</option>
						<option>italy</option>
						<option>hahha</option>
					</select>
				</div>
			</div>
		</div>

		<div class="form-group">
			<div class="row">
				<div class="col-xs-1 col-sm-1 col-xs-offset-1 col-sm-offset-1 text-center">
					<label for="range-1a">價格選取</label>
				</div>

				<div class="col-xs-9 col-sm-9 text-center">
					<input type="text" id="price_slier" name="price_slier" value="" />
				</div>
			</div>
		</div>

		<div class="form-group text-center">
			<p class="text-muted"><strong><h2>附近的美味家庭餐館</h2></strong></p>
			<p class="text-muted">
				<h3>輕鬆嘗鮮</h3></p>
		</div>

		<div class="form-group" id="map">
			<div id="map"></div>
		</div>

		<div class="form-group text-center">
			<p class="text-muted"><strong><h2>推薦的好食處</h2></strong></p>
			<p class="text-muted">
				<h3>Recommand to You!</h3></p>
		</div>

		<div id="image-container">
			<div class="form-group">
				<div class="row">
					<div class="col-xs-1 col-sm-1"></div>
					<div class="col-xs-10 col-sm-10">
						<li class="is-loading"><img src="//lorempixel.com/369/355/?444" /></li>
						<li class="is-loading"><img src="//lorempixel.com/316/293/?586" /></li>
						<li class="is-loading"><img src="//lorempixel.com/652/531/?221" /></li>
						<li class="is-loading"><img src="//lorempixel.com/636/429/?670" /></li>
						<li class="is-loading"><img src="//lorempixel.com/320/430/?203" /></li>
						<li class="is-loading"><img src="//lorempixel.com/483/423/?640" /></li>
						<li class="is-loading"><img src="//lorempixel.com/483/362/?713" /></li>
					</div>
					<div class="col-xs-1 col-sm-1"></div>
				</div>
			</div>
		</div>

	</body>

</html>