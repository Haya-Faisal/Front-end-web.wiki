When I check my midterm website using the wave extension, it gives me a total score of 7.6/10 with one error and one contrast error. The error is that the search button does not have a label to it. So I added this line <input type="text" placeholder="Enter book title" id="searchInput" aria-label="Book Title">, in the html code. I actually first added this line,<label>
  Book Title:
  <input type="text" placeholder="Enter book title" id="searchInput">
</label>. But since it was adding the Booktitle as a separate text above the input container, it started giving a contrast problem.  The contrast error is that the logo's color is merging a bit with the background color. It can be fixed if I change the logos color from #B3060E to #EC0914. 

This is the link to the website: https://haya-faisal.github.io/Front-end-web/bookflix/

<img width="1888" height="688" alt="image" src="https://github.com/user-attachments/assets/0ca36459-0079-4bf5-bf1a-9808e7f3d774" />
