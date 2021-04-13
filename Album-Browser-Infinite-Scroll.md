Basic inifinite scrolling has been added for Album pages but there is room for improvements:

## Return to scrolled position on back button
Will require figuring out what the last viewed filter/page was and restoring it, then implementing a reverse infinite scroll to handle scrolling upwards.

**Psuedo code flow**

```js
current_page = 5;
last_viewed_page = 5;
album_load_size = 25;

onLoad() {

	if (last_viewed_page) {

		// base_offset holds the offset position of the first album 
		//in the last viewed page range.
		const base_offset = last_viewed_page * album_load_size;
		// base_offset = 125
		
		// offset will be the true starting offset for the API call.
		const offset = base_offset - last_viewed_page;
		// offset = 100
		
		// size will be three times the standard album_load_size prop.
		// This will ensure that there is a buffer of one page's worth 
		// of items above the current page, as well as below.
		const size = album_load_size * 3;
		// size = 75
		
		api.getAlbumList(filter, {size: size, offset: });
		
		// Put the scroll position half way down (or wherever the first
		// item of last loaded page is).
		contentAreaElement.scroll({top: 50%});
	}
}


```
