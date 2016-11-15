# Setup instructions

`<link rel="stylesheet" href="css/style.css">`

`<script src="js/build/loader-full.js"></script>`

## Showing the loader.
Show the loader is very easy , just need call the next function.

`$.loaderFull();`

## Hide the loader

`$.loaderFull.remove();`

## Custom options.

* backgroundLoader: Background color to show
* textLoader : Text that appear while show the loader
* colorTextLoader : Color of the text
* colorLoader : Color for animation spin
* transparentLoader : Indicates if the background have a opacity

## Example.

`$.loaderFull({`
	`backgroundLoader : "#222222",`
	`colorTextLoader : "#fff",`
	`colorLoader : "#fff",`
	`textLoader : "please wait....",`
	`transparentLoader: true});`
