# JavaScript snippets

Useful pieces of JavaScript that aren't part of UFX itself.

## Error handler

Useful for debugging on a phone

    window.onerror = function (message, url, line, col, errorobj) {
    	let stack = errorobj === undefined ? undefined : errorobj.stack
    	document.body.innerHTML = `
    		<p>Error in: ${url}
    		<p>line ${line}
    		<pre>${message}
    		
    ${stack}</pre>
    	`
    }

Pre-ES5 version:

    window.onerror = function (message, url, line, col, errorobj) {
    	var stack = errorobj === undefined ? undefined : errorobj.stack
    	document.body.innerHTML = [
    		"<p>Error in: " + url,
    		"<p>line " + line,
    		"<pre>" + message,
    		"",
    		"" + stack + "</pre>"
    	].join("\n")
    }