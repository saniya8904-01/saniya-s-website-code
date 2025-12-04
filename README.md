# saniya-s-website-code
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Recipe Book</title>
    <link rel="stylesheet" href="style.css">
</head>

<body class="submit-page">

<!-- NAVBAR -->
<nav>
    <div class="logo">Recipe Book</div>
    <ul>
        <li onclick="scrollToSection('home')">Home</li>
        <li onclick="scrollToSection('recipes')">Recipes</li>
    </ul>
    <button id="darkBtn" onclick="toggleDark()">Dark Mode</button>
</nav>

<!-- HERO SECTION -->
<div id="home" class="hero-section">
    <img src="https://i.pinimg.com/1200x/25/c1/ea/25c1ea3d44ba8df0115adf4ca33144e9.jpg" class="hero-img">
    <h1 class="hero-text">Welcome to Recipe Book</h1>
    <p class="hero-subtext">Find the best recipes crafted for you</p>
</div>

<!-- MAIN CONTENT -->
<main id="recipes">

    <input type="text" id="searchBar" placeholder="Search recipes..." onkeyup="searchRecipe()">

    <div class="filter-buttons">
        <button onclick="filterCategory('all')">All</button>
        <button onclick="filterCategory('healthy')">Healthy</button>
        <button onclick="filterCategory('drinks')">Drinks</button>
        <button onclick="filterCategory('breakfast')">Breakfast</button>
    </div>

    <h2 class="section-title">Recipes</h2>

    <!-- ADD ID HERE -->
    <div class="recipe-container" id="recipeContainer">

        <!-- STATIC RECIPES (your original cards) -->
        <div class="recipe-card avo" data-category="healthy"
             onclick="openRecipe('Avocado Toast','Creamy avocado on toasted sourdough with spices.')">
            <h3>Avocado Toast</h3>
            <p>Creamy avocado on toasted sourdough.</p>
        </div>

        <div class="recipe-card parfait" data-category="healthy"
             onclick="openRecipe('Greek Yogurt Parfait','Layers of yogurt, granola & berries.')">
            <h3>Greek Yogurt Parfait</h3>
            <p>Layers of yogurt & berries.</p>
        </div>

        <div class="recipe-card quinoa" data-category="healthy"
             onclick="openRecipe('Quinoa Veggie Bowl','High-protein quinoa loaded with veggies.')">
            <h3>Quinoa Veggie Bowl</h3>
            <p>High-protein quinoa with veggies.</p>
        </div>

        <div class="recipe-card pb" data-category="drinks"
             onclick="openRecipe('Peanut Butter Banana Smoothie','Creamy, high-energy smoothie.')">
            <h3>P.B. Banana Smoothie</h3>
            <p>High-energy smoothie.</p>
        </div>

        <div class="recipe-card chia" data-category="healthy"
             onclick="openRecipe('Chia Pudding','Overnight chia pudding with fruits.')">
            <h3>Chia Pudding</h3>
            <p>Chia pudding with fruits.</p>
        </div>

        <div class="recipe-card hummus" data-category="healthy"
             onclick="openRecipe('Veggie Hummus Wrap','Healthy wrap with veggies.')">
            <h3>Veggie Hummus Wrap</h3>
            <p>Healthy wrap.</p>
        </div>

        <div class="recipe-card berry" data-category="breakfast"
             onclick="openRecipe('Berry Oats Smoothie Bowl','Thick smoothie topped with nuts.')">
            <h3>Berry Smoothie Bowl</h3>
            <p>Thick smoothie bowl.</p>
        </div>

        <div class="recipe-card pancake" data-category="breakfast"
             onclick="openRecipe('Protein Pancakes','Soft and fluffy pancakes.')">
            <h3>Protein Pancakes</h3>
            <p>Soft pancakes.</p>
        </div>

        <div class="recipe-card detox" data-category="drinks"
             onclick="openRecipe('Cucumber Detox Water','Refreshing hydrating drink.')">
            <h3>Cucumber Detox Water</h3>
            <p>Hydrating drink.</p>
        </div>

        <div class="recipe-card rainbow" data-category="healthy"
             onclick="openRecipe('Rainbow Salad','Colorful crisp salad.')">
            <h3>Rainbow Salad</h3>
            <p>Colorful crisp salad.</p>
        </div>

    </div>

    <!-- Mood Strip -->
    <div class="mood-strip">
        <button onclick="showSuggestion('low-energy')">Low Energy</button>
        <button onclick="showSuggestion('stress')">Stress</button>
        <button onclick="showSuggestion('cravings')">Cravings</button>
        <button onclick="showSuggestion('quick-meal')">Quick Meal</button>
    </div>

    <!-- Quote Strip -->
    <div class="quote-strip">
        <button onclick="randomQuote()">Show Health Quote</button>
    </div>

</main>

<!-- POPUP MODAL -->
<div id="recipeModal">
    <div class="modal-content">
        <span id="closeModal" onclick="closeRecipe()">×</span>
        <h2 id="modalTitle"></h2>
        <p id="modalDesc"></p>
    </div>
</div>

<div class="top-bar"></div>

<a href="submit.html">
    <button class="submit-btn">Submit a Recipe</button>
</a>


<!-- ================== DYNAMIC RECIPE LOADER ================== -->
<script>
// LOAD SAVED RECIPES FROM BACKEND
async function loadSavedRecipes() {
    try {
        const res = await fetch("/api/recipes");
        const recipes = await res.json();

        const container = document.getElementById("recipeContainer");

        recipes.forEach(r => {
            const card = document.createElement("div");
            card.className = "recipe-card";
            card.setAttribute("data-category", r.category || "custom");

            card.innerHTML = `
                <h3>${r.name}</h3>
                <p>${Array.isArray(r.ingredients) ? r.ingredients.join(", ") : r.ingredients}</p>
            `;

            card.onclick = () => openRecipe(r.name, r.instructions);
            container.appendChild(card);
        });

    } catch (err) {
        console.error("Error loading saved recipes", err);
    }
}

// Load recipes on page load
loadSavedRecipes();
</script>

<script src="script.js"></script>
<script> 
    loadSavedRecipes();
</script>
</body>
</html>
