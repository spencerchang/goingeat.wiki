$(function() {
	// for datetimepicker
	$(".datepicker").datetimepicker({
		timepicker: false,
		scrollInput: false,
		format: 'Y-m-d',
		minDate:0,
		maxDate:'+1971/01/01'
	});
	
	$.datetimepicker.setLocale('zh-TW');

	// for range slider
	$("#price_slier").ionRangeSlider({
		type: "double",
		min: 0,
		max: 10000,
		step: 50,
		grid: true,
		grid_num: 20
	});

	// for img loaded
	var $container = $('#image-container');

	$container.imagesLoaded().progress(onProgress);

	// triggered after each item is loaded
	function onProgress(imgLoad, image) {
		// change class if the image is loaded or broken
		var $item = $(image.img).parent();
		$item.removeClass('is-loading');
		if(!image.isLoaded) {
			$item.addClass('is-broken');
		}
	}

});