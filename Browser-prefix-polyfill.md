UFX does not support any browser-prefixed HTML5 features. The code on this page will make UFX compatible with browsers that only support browser-prefixed versions.

	// Run before calling UFX.audio.init
	window.AudioContext = window.AudioContext || window.webkitAudioContext

	// Run before calling UFX.maximize
	canvas.requestFullscreen = canvas.requestFullscreen
		|| canvas.mozRequestFullScreen
		|| canvas.webkitRequestFullScreen
	document.exitFullscreen = document.exitFullscreen
		|| document.webkitExitFullscreen
		|| document.mozCancelFullScreen
		|| document.msExitFullscreen
	window.addEventListener("mozfullscreenchange", UFX.maximize.onfullscreenchange)
	window.addEventListener("webkitfullscreenchange", UFX.maximize.onfullscreenchange)
	UFX.maximize.getfullscreenelement = (() => document.fullscreenElement
		|| document.mozFullScreenElement
		|| document.webkitFullscreenElement
		|| document.msFullscreenElement)
