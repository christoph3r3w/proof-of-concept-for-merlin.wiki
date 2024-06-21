# Design / Build

In this iteration, I wanted to fix, highlight, and update all the game logic code that I've written. This meant a lot of tweaking of the server-side code and many small additions that increased the usability and enjoyment of the project.

# Game logic 

https://github.com/christoph3r3w/proof-of-concept-for-merlin/assets/144007933/8a656442-54f8-4ac4-a5a0-e7d7c115bdb3

## CSS

```CSS

/* /////////////////main content  */
body:has(.pageOne) {
	.mainGrid
		> div:nth-of-type(-n + 2):not(:nth-of-type(6)):not(:nth-of-type(5)) {
		opacity: 0.1;
		pointer-events: none;
	}
}
body:has(.pageTwo)
	.mainGrid
	> div:nth-of-type(-n + 2):not(:nth-of-type(6)):not(:nth-of-type(5)) {
	opacity: 0.1;
	pointer-events: none;
}

body:has(.pageThree)
	.mainGrid
	> div:nth-of-type(-n + 1):nth-of-type(8):not(:nth-of-type(6)):not(
		:nth-of-type(5)
	) {
	opacity: 0.1;
	pointer-events: none;
}

```

> Every level should reveal a new block on the brewing table.

## server-side / cleint-side

```JS
// level 1

			let previousView = view;

			if (bodycounter === 0) {
				collection = getUniqueValues(archive); // Ensure collection is updated
				if (
					JSON.stringify(sortArray(archive.map(Number))) ===
					JSON.stringify([2, 3, 4])
				) {
					view = "brew2";
					bodycounter++;
					lives = 3;
					archive.length = 0;
					console.log("level 1 cleared");
				} else if (archive.length < 3) {
					view = "brew";
					collection = getUniqueValues(archive); // Ensure collection is updated
					console.log("next one");

```

> A way to check if a potion was brewed or other conditions

> ### commits
> *  https://github.com/christoph3r3w/proof-of-concept-for-merlin/commit/b736d02dfc560106d78fd9620f0e2abe2aebf325

> * https://github.com/christoph3r3w/proof-of-concept-for-merlin/commit/e6367ba5ff45b9380f7956e170dd8a9b7db16e80

# Bad-brew page 2

https://github.com/christoph3r3w/proof-of-concept-for-merlin/assets/144007933/6145fa0b-3c08-4a27-881b-3cbcafc647ae

## server-side 

```JS
// nasty brew
app.get("/brew/bad-brew", (req, res) => {
	Promise.all([fetchJson(IngrUrl), fetchJson(potionsUrl)])
		.then(([ingredientsData, potionsData]) => {
			archive.length = 0;
			collection;
			res.render("bad-brew", {
				ingredients: ingredientsData,
				potions: potionsData,
				collection,
				bodycounter,
				previousView,
			});
			console.log("page1 success", `bodycounter ${bodycounter}`);
		})
		.catch((err) => alert("home failed"));
});


```

## cleint-side

```JS
<script>
    document.addEventListener('DOMContentLoaded', (event) => {
               // Get the previous view from the URL parameters
               const urlParams = new URLSearchParams(window.location.search);
               const previousView = urlParams.get('previousView');
               console.log(previousView,urlParams);
   
               // Redirect back to the previous view after a delay
               setTimeout(() => {
                   if (previousView) {
                       window.location.href = previousView;
                       console.log(previousView,urlParams);
                   } else {
                       window.location.href = '/brew'; // Default redirect if previousView is not found
                       console.log('not found');
                   }
               }, 2000); // delay
           });   
 </script>


```

> ### commits
> *  https://github.com/christoph3r3w/proof-of-concept-for-merlin/commit/759301ca10f8051658d096d96b0bcd2ea175fbf9

> * https://github.com/christoph3r3w/proof-of-concept-for-merlin/commit/9635ee6dbba7a88278edc6e5dd3977aa60ec11d8

# components/feature 3

## html
## CSS
## server-side / cleint-side
