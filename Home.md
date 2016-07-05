<!DOCTYPE html>
<html>

	<head>
		<meta charset="utf-8" />
		<title>Goingeat</title>

		<!-- Latest compiled and minified CSS -->
		<link rel="stylesheet" href="./css/lib/bootstrap/bootstrap.min.css">

		<!-- main CSS -->
		<link rel="stylesheet" href="./css/main.css">

		<!--jquery 1.12.4-->
		<script src="./js/lib/jquery/jquery-1.12.4.min.js"></script>

		<!-- Latest compiled and minified JavaScript -->
		<script src="./js/lib/bootstrap/bootstrap.min.js"></script>

		<!--tweenmax 1.18.5-->
		<script src="./js/lib/TweenMax/TweenMax.min.js"></script>

		<!--jquery.placeholder v2.3.1-->
		<script src="./js/lib/jquery.placeholder/jquery.placeholder.min.js"></script>
	</head>

	<body>
		<div class="form-group">
			<div class="row">
				<div class="col-xs-12 col-sm-12">
					<img src="https://a0.muscache.com/airbnb/static/P1F1.jpg" />
				</div>

				<div class="col-xs-10 col-sm-10 col-xs-offset-2 col-sm-offset-2" id="find_block">
					<div class="form-inline">
						<div class="form-group">
							<input type="text" class="form-control" placeholder="品味各地" name="region">
						</div>
						<div class="form-group">
							<select class="form-control">
							  <option>所有菜系</option>
							  <option>義大利菜</option>
							  <option>家常菜</option>
							</select>
						</div>
						<div class="form-group">
							<input type="text" class="form-control" placeholder="預定時間-起" name="start_time">
						</div>
						<div class="form-group">
							<input type="text" class="form-control" placeholder="預定時間-迄" name="end_time">
						</div>
						<div class="form-group">
							<button type="button" class="btn btn-danger">搜索</button>
						</div>
					</div>
				</div>
			</div>
		</div>
		
		<div class="form-group text-center">
			<p class="text-muted"><strong><h2>世界上的家庭餐館</h2></strong></p>
			<p class="text-muted"><h3>探索各地特色</h3></p>
		</div>
		
		<div class="form-group" id="map">
			map
		</div>
		
		<div class="form-group text-center">
			<p class="text-muted"><strong><h2>附近的好食處</h2></strong></p>
			<p class="text-muted"><h3>Near By You!</h3></p>
		</div>
		
		<div class="form-group" id="map">
			near by map
		</div>
		
		<div class="form-group text-center">
			<p class="text-muted"><strong><h2>特色菜系</h2></strong></p>
			<p class="text-muted"><h3>Favorite food style you will like </h3></p>
		</div>
		
		
	</body>

</html>