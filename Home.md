# Setup instructions

When you download the files you need , only load like this:

`<link rel="stylesheet" href="css/style.css">`

`<script src="http://ajax.aspnetcdn.com/ajax/jQuery/jquery-3.1.1.min.js"></script>`

`<script src="js/build/loader-full.js"></script>`

## Showing the preloader.
Show the loader is very easy , just need call the next function.

`$.loaderFull();`

## Hide the preloader

`$.loaderFull.remove();`

## Custom options.

* backgroundLoader: Background color to show
* textLoader : Text that appear while show the preloader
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