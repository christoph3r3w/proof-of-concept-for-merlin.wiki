# Design / Build

They initially gave us a design idea, but I decided to ditch it and go with my concept since they wanted a reimagined version of theirs. 
<img width="300" src="https://github.com/christoph3r3w/proof-of-concept-for-merlin/assets/144007933/02807567-f0f0-4dd8-b4cc-80e894685e62">



<br>
<br>

**Here below you can see the design methods I applied for this new design concept.**


## uml sitemap ui-state

<img  width="750" src="https://github.com/christoph3r3w/proof-of-concept-for-merlin/assets/144007933/cffb7b33-2b2d-4139-ab97-273fc79b72dc">

<br>
<br>

# Brewing table

<img  width="700" src="https://github.com/christoph3r3w/proof-of-concept-for-merlin/assets/144007933/3926650d-fba6-4666-8f64-a5a032027220">

&darr;

<img  width="700" src="https://github.com/christoph3r3w/proof-of-concept-for-merlin/assets/144007933/32f2fa81-fbfe-4e70-8c27-140912f9aaad">

&darr;

<img  width="700" src="https://github.com/christoph3r3w/proof-of-concept-for-merlin/assets/144007933/022475e6-3dbe-44c7-bf65-e9f0ca1a2ca3">


## HTML & CSS 

```HTML
		<section class="table" >
			<form action="/brew" method="post" class="mainGrid" >
				<!-- <input type="hidden" name="current-level" value="1"> -->
				<img src="/assests/bed2591f723244f07bc4bf382f97103c.gif" alt="">
				<!-- top -->
				<div class="top top_1">
					<fieldset class="block_t_1">
						<%- include('./partials/grid-block',{start:"2",end:"6",gridName:"_t_1"}) %>


					</fieldset>
				</div>  
				<div class="top top_2" >
					<fieldset class="block_t_2">
						<%- include('./partials/grid-block',{start:"6",end:"10",gridName:"_t_2"}) %>


					</fieldset>				
				</div>
				<div class="top top_3" >
					<fieldset class="block_t_3">
						<%- include('./partials/grid-block',{start:"17",end:"25",gridName:"_t_3"}) %>


					</fieldset>				
				</div>
				<!-- mid -->
				<div class="mid mid_1" >
					<fieldset class="block_m_1">
						<%- include('./partials/grid-block',{start:"9",end:"10",gridName:"_m_1"}) %>


					</fieldset>				
				</div>  

```
> ### commits

> * https://github.com/fdnd-task/proof-of-concept/commit/3c4d0d011b27ae48618a2381b4653910c223bdb4

> * https://github.com/fdnd-task/proof-of-concept/commit/745864f5ea572d7e2a8310e67c88bbaead5809e3

## server-side / client-side
?

<br>
<br>

# Sidebar 

<img  width="700" src="https://github.com/christoph3r3w/proof-of-concept-for-merlin/assets/144007933/24e40e7b-49b1-4534-98b3-e324f6a21d2f">

&darr;

<img  width="700" src="https://github.com/christoph3r3w/proof-of-concept-for-merlin/assets/144007933/38e1d270-fcff-44b2-8e21-f42d4dc77f6c">

&darr;

<img  width="700" src="https://github.com/christoph3r3w/proof-of-concept-for-merlin/assets/144007933/e0fe6975-36a1-4ece-8572-29ad53a673d4">



## HTML & CSS 

* **menu potion details on hover**

```HTML

<% potions.slice(start, end).forEach(postion => { %>

	<li class="item<%= postion.id %>" title="<%= postion.name %>" data-rarity="<%= postion.rarity %>" data-value="<%= postion.ingredients %>" data-id="<%= postion.id %>" >
		<h2><%= postion.name %></h2>
		<img src="<%= postion.asset %>" alt="<%= postion.name %>">
		<p><%= postion.description %></p>
		<p><%= postion.rarity %></p>
		<p>
			<%= postion.ingredients %>
		</p>
	</li>

	
	<% }) %>

```


```CSS
 body:has(.aside_1 ul > li:nth-last-of-type(n)[data-value="0"]:is(:hover, :focus-within))  .mainGrid  label[data-value="0"]{
	position: relative;
	background-color: palegoldenrod;
	box-shadow: 1px 1px 77px 90px rgba(238, 232, 170, 0.511);
	animation: float 3s .5s;
}  

```

> ### commits

> * https://github.com/fdnd-task/proof-of-concept/commit/acb8fb3bbb98d41500b109b2773120ee71d9ebc2

> * https://github.com/fdnd-task/proof-of-concept/commit/fd1bfe2f79749e8f1cfc88a8c78d05b8182d66a2

<br>

## cleint-side

* **hover functions**

```JS
// mouse over
function MouseOver1(event) {
	const liValue = event.currentTarget.value;
	let tablePieces = document.querySelectorAll(
		`.mainGrid fieldset label[data-value="${liValue}"]`
	);
	// let tablePieces = document.querySelectorAll(`.mainGrid fieldset label`).dataset.liColor
	if (tablePieces) {
		tablePieces.forEach((tablePiece) => {
			// tablePiece.style.background = 'out';
			// tablePiece.classList.add("itemSelect");


			// const liColor = tablePiece.getAttribute('color');
			const liColor = tablePiece.dataset.color;


			// console.log("color", liColor,tablePiece.parentElement )
			tablePiece.parentElement.style.background = liColor;
		});
	}
}


// mouse out
function Mouseout1(event) {
	const liValue = event.currentTarget.value;
	// use currentTarget to get the parent element instead of the parent and the child


	let tablePieces = document.querySelectorAll(
		`.mainGrid fieldset label[data-value="${liValue}"]`
	);
	if (tablePieces) {
		// console.log('tablePiece out');
		tablePieces.forEach((tablePiece) => {
			// tablePiece.classList.remove("itemSelect");
			tablePiece.parentElement.style.background = "";
		});
	}
}

```

# components/feature 3

## html
## CSS
## server-side / cleint-side
