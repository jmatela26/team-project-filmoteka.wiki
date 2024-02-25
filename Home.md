Welcome to the team-project-filmoteka wiki!
# JS Sources
## 1. **api-service.js**
 getBySearchQuery(query, page): This function takes a search query and a page number as parameters. It sends a GET request to the TMDb API’s search endpoint to find movies that match the query. The results are paginated, and the page number specifies which page of results to return.
getPopularFilms(page): This function takes a page number as a parameter. It sends a GET request to the TMDb API’s trending endpoint to retrieve a list of popular movies for the week. The results are paginated, and the page number specifies which page of results to return.
getGenres(): This function sends a GET request to the TMDb API’s genre list endpoint to retrieve a list of all movie genres.
getFilmById(id): This function takes a movie ID as a parameter. It sends a GET request to the TMDb API’s movie endpoint to retrieve details about a specific movie.
getFilmsByIdArray(arrayOfIds): This function takes an array of movie IDs as a parameter. It sends a GET request for each ID in the array to the TMDb API’s movie endpoint to retrieve details about each movie. It uses Promise.all to wait for all requests to complete before returning the data.
getFilmByGenreId(id, page): This function takes a genre ID and a page number as parameters. It sends a GET request to the TMDb API’s discover endpoint to find movies that belong to a specific genre. The results are paginated, and the page number specifies which page of results to return.
onfetchTrailers(id): This function takes a movie ID as a parameter. It sends a GET request to the TMDb API’s movie videos endpoint to retrieve trailers for a specific movie. If an error occurs during the fetch operation, it logs the error message to the console.
The BASE_URL and API_KEY constants at the top of the file are used to construct the URLs for the API requests. The API_KEY is a unique identifier that the TMDb API uses to authenticate requests. Note that this key should be kept secret and not exposed in a public codebase or client-side JavaScript. In a real-world application, you’d likely store it in a secure environment variable or server-side configuration.

The axios library is used to send the HTTP requests. It returns a promise that resolves to the response from the TMDb API. The await keyword is used to pause the execution of the function until the promise resolves. The resolved value (the response from the TMDb API) is then returned from the function. The async keyword is used to declare a function as asynchronous, meaning it can contain await expressions.

The export statement at the end of the file makes the functions available for import by other modules. This allows the functions to be used elsewhere in the application, such as in a React component that needs to fetch data from the TMDb API.

This code is a good example of how to structure API interactions in a modular way, with each function responsible for a specific type of request. This makes the code easier to understand, test, and maintain.

## 2. handlers.js
attached to a home link click event. It prevents the default action, updates the state to represent the home page (trends), and updates the interface.
myLibLinkClick(e): Similar to the above, but this function is for a library link click event. It updates the state to represent the library page (watched films) and updates the interface.
checkReloadSite(): This function checks the current page type and adjusts the header and navigation link styles accordingly.
onFormSubmit(e): This function is likely attached to a form submission event. It prevents the default action, checks if the input is empty, and if not, updates the state to represent a search page with the input as the search query, then updates the interface.
libTypeWatchedBtnClick(e) and libTypeQueueBtnClick(e): These functions are likely attached to button click events. They update the state to represent the library page with either watched films or queued films, then update the interface.
onPaginatorClick(page): This function updates the current page number in the state and updates the interface.
onGalleryClick(e): This function is likely attached to a gallery item click event. It prevents the default action, checks if a film ID can be retrieved from the clicked item, and if so, updates the state to open a modal with the film ID, then updates the interface.
onOpenTeamModal(e): This function is likely attached to a team modal open event. It prevents the default action, updates the state to open a modal without a film ID, then updates the interface.
onCloseModalWindow(): This function updates the state to close any open modal and updates the interface.
onKeyBoardClick(e): This function handles keyboard events. If the Escape key is pressed, it closes the modal. If the right or left arrow key is pressed and a modal with a film ID is open, it switches to the next or previous film in the gallery, respectively.
onModalBackdropClick(e): This function is likely attached to a click event on the modal backdrop. If the backdrop was clicked (not a child element), it closes the modal.
openModal(): This function opens a modal by updating the interface and adding event listeners for closing the modal.
closeModal(): This function closes a modal by updating the interface, removing the event listeners added by openModal(), and clearing the modal content. If a modal with a film ID was open, it also removes the modal button listeners.
onModalBtnWatchedClick(): This function handles a click event on a “watched” button in a modal. It checks if the film ID of the open modal is in the “watched” list in local storage. If it is, it removes it; if it isn’t, it adds it. If the film ID was also in the “queue” list, it removes it from that list. It then updates the button text and the interface.
onModalBtnQueueClick(): This function is similar to onModalBtnWatchedClick(), but it handles a click event on a “queue” button and operates on the “queue” list in local storage.

## 3.listeners.js
This JavaScript code is primarily focused on event handling. It imports a set of references from a refs module and a set of event handlers from a handlers module. It also imports an event handler from a renderGenres module.

The code then adds event listeners to various elements in the refs object. These listeners trigger the corresponding imported event handlers when the associated events occur.

addFormListenerHome: This function adds ‘submit’ and ‘click’ event listeners to the search form and genres dropdown button respectively. The event handlers onFormSubmit and onDropBtnClick are triggered when these events occur.
addFormListenersSearch: This function adds a ‘submit’ event listener to the search form. The event handler onFormSubmit is triggered when a submit event occurs.
removeFormListenerHome: This function removes ‘submit’ and ‘click’ event listeners from the search form and genres dropdown button respectively.
addBtnHeaderListener: This function adds ‘click’ event listeners to the ‘watched’ and ‘queue’ buttons. The event handlers libTypeWatchedBtnClick and libTypeQueueBtnClick are triggered when these events occur.
removeBtnHeaderListener: This function removes ‘click’ event listeners from the ‘watched’ and ‘queue’ buttons.
These functions are exported at the end of the module, making them available for use in other parts of the application. The purpose of this code is to dynamically add and remove event listeners as needed, which can help optimize performance and prevent unwanted side effects in the application.

## 4. scrollToTop.js
designed to handle scroll events and implement a “scroll to top” feature on a webpage.

It imports a set of references from a refs module.
It adds a ‘click’ event listener to the scrolltop element. When this element is clicked, the scrollToTop function is triggered.
It also adds a ‘scroll’ event listener to the document. When a scroll event occurs, the handleScroll function is triggered.
The handleScroll function does the following:

It calculates the total scrollable height of the root element (scrollTotal).
It checks if the root element has been scrolled. If it has (i.e., scrollTop / scrollTotal > 0), it adds the showBtn class to the scrolltop element, making the “scroll to top” button visible. If not, it removes the showBtn class, hiding the button.
The scrollToTop function scrolls the root element to the top of the page in a smooth manner.

The handleScroll and scrollToTop functions are exported for use in other parts of the application. This code helps improve user experience by providing a convenient way to navigate back to the top of the page.

## 5. setGenres.js
This JavaScript function, setGenres, is used to map genre IDs to their corresponding genre objects in a dataset.

It takes two parameters: data and genres. data is an object that contains an array of results, each with a genre_ids array. genres is an object that contains an array of genre objects, each with an id.
The function iterates over each result in data. For each result, it creates an empty genres array.
Then, for each genre ID in the result’s genre_ids array, it finds the corresponding genre object in the genres parameter where the genre object’s id matches the genre ID. This genre object is then pushed to the result’s genres array.
After all the genre IDs in all the results have been replaced with their corresponding genre objects, the function returns the modified data.
The setGenres function is exported for use in other parts of the application. This function helps enrich the dataset by replacing genre IDs with their corresponding genre objects, making the data more readable and useful

## 6.spiner.js
This JavaScript code is used to hide a preloader element once the window has fully loaded.

window.addEventListener('load', () => {...}): This line of code adds an event listener to the window object. The event listener listens for the ‘load’ event, which is fired when the entire page has loaded. This includes all dependent resources such as stylesheets and images.
document.querySelector('.preloader'): This line of code selects the first HTML element with the class ‘preloader’.
.style.display = 'none': This line of code sets the CSS display property of the preloader element to ‘none’, effectively hiding it from view.
.style.visibility = 'hidden': This line of code sets the CSS visibility property of the preloader element to ‘hidden’. This makes the element invisible, but it still takes up space in the layout.

## 7. state.js
This JavaScript module is designed to manage the state of a web application, specifically related to page types and elements per page. It also provides functions to read and write the state to the session storage.

SS_KEY, LIB_ELEMENTS_PER_PAGE, HOME_ELEMENTS_PER_PAGE: These are constants that hold the session storage key and the number of elements per page for the library and home pages, respectively.
PAGE_TYPE: This is an object that maps page types to their string identifiers.
state: This is an object that holds the current state of the application, including the current page type, current page number, search string, whether a modal is open, and the ID of the film in the modal.
readState(): This function attempts to read the saved state from the session storage. If it exists, the function returns the parsed state; otherwise, it returns the initial state.
writeState(state): This function takes a state object as a parameter and writes it to the session storage.
The readState, writeState, PAGE_TYPE, LIB_ELEMENTS_PER_PAGE, and HOME_ELEMENTS_PER_PAGE are exported for use in other parts of the application. This module helps maintain and manipulate the state of the application in a structured and consistent manner.

## 8. themePreference.js
This JavaScript module is designed to manage the theme of a webpage. It provides functions to switch between a light and dark theme based on user interaction and saved preferences.

It first gets a checkbox element with the ID ‘switch’ from the DOM.
It adds an event listener to this checkbox that triggers the onChangeThemeClick function when the checkbox’s state changes.
The onChangeThemeClick function does the following:

It retrieves the current theme from local storage.
If the current theme is ‘dark’, it changes the theme to light, and vice versa.
The setDefaultTheme function does the following:

It retrieves the current theme from local storage.
If no theme is set, it sets the theme to ‘light’.
If the theme is ‘dark’, it checks the checkbox and changes the theme to dark. Otherwise, it changes the theme to light.
The changeThemeToDark and changeThemeToLight functions do the following:

They set the ‘data-theme’ attribute of various elements in the DOM to ‘dark’ or ‘light’, respectively.
They save the current theme to local storage.
The setDefaultTheme function is exported for use in other parts of the application. This module helps provide a dark mode feature to the webpage, improving accessibility and user experience.
