This is the midterm project: https://haya-faisal.github.io/Front-end-web/bookflix/

This is the final project: http://159.203.105.25:8080/

This is the code of it: https://github.com/[Haya-Faisal/bookflix](https://github.com/Haya-Faisal/bookflix)

## What I changed:
### 1. Added dynamic searching
I used Google Books API to do this. Whan the page loads, it initializes the listeners which are as following:

1.**Focus**: It triggers the handleSearchActive function and moves the search bar a little bit up. The handleSearchActive function hides the ready to read, makes sure the search bar goes a bit up and starts showing suggestions if there is text in the search bar. 

2.**Input**: When the user types in any letter, it triggers the HandleSearchInput function. this function shows suggestions according to what is typed in the input container using the showsuggestions and hidesuggestions function.

`if (query.length > 0) {
        // Debounce the API calls
        searchTimeout = setTimeout(() => {
            showSuggestions(query);
        }, 300);
    } else {
        hideSuggestions();
    }`

3.**Blur**: When the user clicks outsidee of the search, box it calls the handlesearchblur function. This just hides all of the suggestions and also delete and characters in the search bar.

4.**KeyPress**: It class the handlekeypress function that basically searches the book either that is in the container or the book that the user has clicked from the suggestion box by calling the handlesearch function. This function stores the data of the new book searched and then relocates to the second.html page. 

5.**Keydown**:This helps handle arrow key navigation in the suggestion box.

6.**Click**: So this also calls the handlesearch function. this function takes in the book name searched, and calls the fetchbooksuggestion function. This function fetches the url information with the help of this line 
```const response = await fetch(``
            ```${GOOGLE_BOOKS_API_URL}?q=${encodeURIComponent(query)}&maxResults=5&key=${GOOGLE_BOOKS_API_KEY}``
        ``);``

Then with the books information, it calls formatbookdata function that basically returns all the information that you see on the second.html page, like the book title, author, image, description etc.

The second.html page calls the secondpaje.js. This first retrieves all of the information stored by the search.js. For the image it tries to get the highest quality image 

`heroImage.src = largeCoverImage || book.coverImage;`

and it also Updates browser tab title to show book info. Next it Pre-fill search bar with previous query and Setups search functionality for new searches. In the second.html, plot and more recommendations page, on the top right is the hamburger icon. I got its inspiration from the [W3schools page](https://www.w3schools.com/howto/howto_css_menu_icon.asp). So the secondpage.js file also handles the animation of the hamburger icon.  

### 2. Added more features to the search page
My initial version didn't have the price information of the book. Also for the reviews, i decided it would look more neater, if instead of showing the reviews, it shows the book's ratings, the number of reviews found, with a link to google books where the users can read the reviews. 
### 3. Generate the plot of the searched book using AI Model
I struggled the most with this part. My initial plan was to use some model from hugging face, transformer.js. It was having two main problems. The first one is most of the codes for the models were available in python. When I was converting it into javascript, it wasn't maybe understanding it or kept on giving errors. Secondly the models where taking forever to generate a summary. Which wasn't ideal. Hence I ended up using Ollama and node.js to run my code on the backend and then display the results at the front end. 

So it first takes the title of the book already searched from the url (Thank you professor Lenin for helping me in figuring it out) then Sends a POST request to api/summary endpoint, Sends the book title as JSON data, Waits for AI-generated summary response, Returns either the summary data or an error. In the server.js file, it takes the booktitle and generates the summary. This is what the system prompt looks like. 
`const systemPrompt = You are a book expert. Provide a concise summary (5-6 sentences) of the given book. Include: main characters, basic plot, and genre. Keep it very brief and factual.;

    const ollamaResponse = await fetch(`${OLLAMA_BASE_URL}/api/chat`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        model: 'qwen2.5:0.5b', // Using the fast model
        messages: [
          { role: 'system', content: systemPrompt },
          { role: 'user', content: `Book: "${bookTitle}"` }
        ],
        stream: false,
        options: {
          temperature: 0.3,  // Lower for more factual responses
          num_predict: 150   // Limit length for speed
        }`

The plot.js then formats the summary in paragraph formats and then displays it. 
### 4. Give recommendations to the user searched book
For this part, I did a very similar assignment in Professor Daniel Shiffmans Computational text A2Z class. So, I basically used that code and tweeked it a bit so that the models ran faster and the CSS went well with the website.

How it works is that the page first creates the following DOM elements 

1.searchForm: The form containing search elements

2.bookInput: Text input for book title

3.searchBtn: Search button

4.modelSelect: Dropdown to choose AI model

5.loading: Loading spinner/indicator

6.results: Container to display recommendations.

Then it loads the vailable AI models by fetching them through /API/tags and then dynamically creates a dropdown for them. Next the getrecommendatiosn function is called which Sends POST request to recommendation API, Sends book title and selected model, and Returns parsed JSON response. Then it formats and displays the results accordingly. I also added some formatting so that the book title and author are bold. 
### 5. Added responsive media queries
Lastly for the media queries, in my midterm project, the description div would come on top of the image div when the screen is being done into a smaller size. So I made sure that there is enough margin of opposite sides of both divs. Also, I wanted the search bar to decrease is size and the screen size decreases and for the elements to move a bit in order.

The background color for all of the pages has remained black. The plot.html and morerecs.html don't have many elements to it and I did that deliberately because I kind of wanted it to remain minimal so that the user can focus on the content. In the future if I came with a better UI for these two pages I might tweek it up.