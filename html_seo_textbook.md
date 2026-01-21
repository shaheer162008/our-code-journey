# HTML & SEO Master Class - Complete Textbook

---

## DAY 1: HTML FOUNDATIONS & STRUCTURE

### 1.1 HTML Basics

**What is HTML?**
HTML (HyperText Markup Language) is the standard markup language for creating web pages. It provides structure and meaning to web content using a system of tags and elements.

**Basic HTML Structure**

Every HTML document starts with this structure:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Page</title>
</head>
<body>
    <h1>Hello World!</h1>
    <p>This is my first webpage.</p>
</body>
</html>
```

**Explanation:**
- `<!DOCTYPE html>` - Declares the document as HTML5
- `<html>` - Root element containing all content
- `<head>` - Contains metadata, title, links to stylesheets
- `<meta charset="UTF-8">` - Sets character encoding
- `<meta name="viewport">` - Makes page responsive on mobile
- `<title>` - Title shown in browser tab
- `<body>` - All visible content goes here

---

### 1.2 Semantic HTML5 Elements

Semantic HTML gives meaning to content, helping both browsers and developers understand the structure.

**Common Semantic Elements:**

```html
<header>
    <nav>
        <a href="/">Home</a>
        <a href="/about">About</a>
    </nav>
</header>

<main>
    <article>
        <h1>Article Title</h1>
        <p>Article content here...</p>
    </article>
    
    <section>
        <h2>Related Topics</h2>
        <p>Section content...</p>
    </section>
    
    <aside>
        <h3>Sidebar</h3>
        <p>Side information...</p>
    </aside>
</main>

<footer>
    <p>&copy; 2024 My Website</p>
</footer>
```

**Why Use Semantic HTML?**
- Improves SEO - Search engines understand page structure
- Better accessibility - Screen readers can navigate properly
- Cleaner code - More readable and maintainable
- Mobile friendly - Easier to style responsively

---

### 1.3 Common HTML Elements

**Headings**

```html
<h1>Main Title - Use Only Once Per Page</h1>
<h2>Subheading</h2>
<h3>Sub-subheading</h3>
<h4>Small heading</h4>
<h5>Smaller heading</h5>
<h6>Smallest heading</h6>
```

**Important:** Use only ONE `<h1>` per page for SEO!

**Paragraphs and Text**

```html
<p>This is a paragraph of text.</p>
<p>Paragraphs are automatically separated with space.</p>

<p>Text with <strong>bold (important)</strong> and <em>italic (emphasized)</em>.</p>

<p>Line breaks:<br>This appears on a new line.</p>
```

**Links**

```html
<!-- Simple link -->
<a href="https://example.com">Click here</a>

<!-- Link to another page on your site -->
<a href="/about">About Us</a>

<!-- Link with title (shows on hover) -->
<a href="/contact" title="Contact us for more info">Contact</a>

<!-- Link that opens in new tab -->
<a href="https://example.com" target="_blank">External Site</a>
```

**Images**

```html
<!-- Basic image -->
<img src="photo.jpg" alt="Description of image">

<!-- Image with width and height -->
<img src="photo.jpg" alt="Photo" width="300" height="200">

<!-- Responsive image with srcset (shows different sizes on different devices) -->
<img 
    src="photo-medium.jpg"
    srcset="photo-small.jpg 480w, photo-medium.jpg 768w, photo-large.jpg 1200w"
    alt="Responsive photo">

<!-- Image with lazy loading (loads only when visible) -->
<img src="photo.jpg" alt="Photo" loading="lazy">
```

**Why Alt Text is Important:**
- SEO: Search engines read alt text
- Accessibility: Screen readers read alt text for visually impaired users
- User experience: Shows if image fails to load

---

### 1.4 Lists

**Unordered List (Bullet Points)**

```html
<ul>
    <li>First item</li>
    <li>Second item</li>
    <li>Third item</li>
</ul>
```

Output:
- First item
- Second item
- Third item

**Ordered List (Numbered)**

```html
<ol>
    <li>First step</li>
    <li>Second step</li>
    <li>Third step</li>
</ol>
```

Output:
1. First step
2. Second step
3. Third step

**Nested Lists**

```html
<ul>
    <li>Fruit
        <ul>
            <li>Apple</li>
            <li>Banana</li>
        </ul>
    </li>
    <li>Vegetables
        <ul>
            <li>Carrot</li>
            <li>Spinach</li>
        </ul>
    </li>
</ul>
```

**Description List**

```html
<dl>
    <dt>HTML</dt>
    <dd>HyperText Markup Language - used to structure web pages</dd>
    
    <dt>CSS</dt>
    <dd>Cascading Style Sheets - used to style web pages</dd>
</dl>
```

---

### 1.5 Tables

Tables organize data in rows and columns.

```html
<table>
    <thead>
        <tr>
            <th>Student Name</th>
            <th>Math</th>
            <th>English</th>
            <th>Science</th>
        </tr>
    </thead>
    
    <tbody>
        <tr>
            <td>Ali</td>
            <td>85</td>
            <td>90</td>
            <td>88</td>
        </tr>
        <tr>
            <td>Fatima</td>
            <td>92</td>
            <td>95</td>
            <td>89</td>
        </tr>
        <tr>
            <td>Hassan</td>
            <td>78</td>
            <td>82</td>
            <td>81</td>
        </tr>
    </tbody>
</table>
```

**Table Elements:**
- `<thead>` - Table header section
- `<tbody>` - Table body (main data)
- `<tfoot>` - Table footer (totals, notes)
- `<tr>` - Table row
- `<th>` - Table header cell (bold, centered)
- `<td>` - Table data cell

---

### 1.6 Forms

Forms collect user input (login, contact, survey, etc.)

```html
<form action="/submit" method="POST">
    <!-- Text input -->
    <label for="name">Full Name:</label>
    <input type="text" id="name" name="name" required>
    
    <!-- Email input -->
    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required>
    
    <!-- Password input -->
    <label for="password">Password:</label>
    <input type="password" id="password" name="password" required>
    
    <!-- Number input -->
    <label for="age">Age:</label>
    <input type="number" id="age" name="age" min="1" max="120">
    
    <!-- Date input -->
    <label for="date">Date:</label>
    <input type="date" id="date" name="date">
    
    <!-- Checkbox -->
    <label>
        <input type="checkbox" name="agree"> I agree to terms
    </label>
    
    <!-- Radio buttons -->
    <label>Gender:</label>
    <label>
        <input type="radio" name="gender" value="male"> Male
    </label>
    <label>
        <input type="radio" name="gender" value="female"> Female
    </label>
    
    <!-- Dropdown -->
    <label for="country">Country:</label>
    <select id="country" name="country">
        <option value="">Select a country</option>
        <option value="pk">Pakistan</option>
        <option value="in">India</option>
        <option value="us">USA</option>
    </select>
    
    <!-- Text area -->
    <label for="message">Message:</label>
    <textarea id="message" name="message" rows="5" cols="40"></textarea>
    
    <!-- Submit button -->
    <button type="submit">Submit Form</button>
    <button type="reset">Clear Form</button>
</form>
```

**Form Attributes:**
- `action` - Where to send form data
- `method` - GET (show in URL) or POST (hide)
- `name` - Identifies the input
- `id` - For styling/targeting
- `required` - Makes field mandatory
- `placeholder` - Hint text in empty field

---

## DAY 2: HTML5 ADVANCED FEATURES & SEO BASICS

### 2.1 Audio and Video

**Audio Element**

```html
<!-- Basic audio player -->
<audio controls>
    <source src="song.mp3" type="audio/mpeg">
    Your browser doesn't support audio.
</audio>

<!-- Audio with multiple controls -->
<audio controls loop autoplay muted>
    <source src="podcast.mp3" type="audio/mpeg">
    <source src="podcast.ogg" type="audio/ogg">
    Your browser doesn't support audio.
</audio>
```

**Video Element**

```html
<!-- Basic video player -->
<video width="640" height="480" controls>
    <source src="movie.mp4" type="video/mp4">
    <source src="movie.ogg" type="video/ogg">
    Your browser doesn't support video.
</video>

<!-- Video with poster image and autoplay -->
<video width="640" height="480" controls poster="thumbnail.jpg" autoplay muted>
    <source src="movie.mp4" type="video/mp4">
    Your browser doesn't support video.
</video>
```

**Attributes:**
- `controls` - Shows play/pause buttons
- `autoplay` - Starts playing automatically
- `loop` - Repeats when finished
- `muted` - Starts without sound
- `poster` - Image shown before video starts

---

### 2.2 Canvas

Canvas is used for drawing graphics with JavaScript.

```html
<!-- Canvas element -->
<canvas id="myCanvas" width="400" height="300"></canvas>

<script>
    // Get canvas and context
    const canvas = document.getElementById('myCanvas');
    const ctx = canvas.getContext('2d');
    
    // Draw rectangle
    ctx.fillStyle = 'blue';
    ctx.fillRect(10, 10, 150, 100);
    
    // Draw circle
    ctx.fillStyle = 'red';
    ctx.beginPath();
    ctx.arc(300, 150, 50, 0, 2 * Math.PI);
    ctx.fill();
    
    // Draw line
    ctx.strokeStyle = 'green';
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.moveTo(10, 200);
    ctx.lineTo(390, 200);
    ctx.stroke();
    
    // Add text
    ctx.fillStyle = 'black';
    ctx.font = '20px Arial';
    ctx.fillText('Canvas Drawing', 150, 250);
</script>
```

---

### 2.3 Geolocation API

Get user's location (with permission):

```html
<button onclick="getLocation()">Get My Location</button>
<p id="location"></p>

<script>
    function getLocation() {
        if (navigator.geolocation) {
            navigator.geolocation.getCurrentPosition(showPosition, showError);
        } else {
            document.getElementById('location').innerHTML = 
                'Geolocation not supported by browser';
        }
    }
    
    function showPosition(position) {
        const latitude = position.coords.latitude;
        const longitude = position.coords.longitude;
        const accuracy = position.coords.accuracy;
        
        document.getElementById('location').innerHTML = 
            `Latitude: ${latitude}<br>Longitude: ${longitude}<br>Accuracy: ${accuracy}m`;
    }
    
    function showError(error) {
        document.getElementById('location').innerHTML = 
            'Error: User denied location access';
    }
</script>
```

---

### 2.4 Meta Tags and SEO

Meta tags provide information about the webpage to search engines and browsers.

**Essential Meta Tags**

```html
<head>
    <!-- Character encoding -->
    <meta charset="UTF-8">
    
    <!-- Viewport for responsive design -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    
    <!-- Page title (most important for SEO) -->
    <title>Best HTML Tutorial in Pakistan | Learn Web Development</title>
    
    <!-- Page description (shows in search results) -->
    <meta name="description" content="Complete HTML and SEO course for beginners. Learn semantic HTML, forms, and SEO optimization techniques.">
    
    <!-- Keywords (less important now but still useful) -->
    <meta name="keywords" content="HTML, CSS, Web Development, SEO, Tutorial">
    
    <!-- Author -->
    <meta name="author" content="Your Name">
    
    <!-- Language -->
    <meta name="language" content="English">
    
    <!-- Refresh page every 30 seconds -->
    <meta http-equiv="refresh" content="30">
    
    <!-- Canonical URL (prevents duplicate content issues) -->
    <link rel="canonical" href="https://example.com/html-tutorial">
</head>
```

**Open Graph (Social Media)**

```html
<meta property="og:title" content="HTML & SEO Master Class">
<meta property="og:description" content="Learn HTML and SEO from scratch">
<meta property="og:image" content="https://example.com/thumbnail.jpg">
<meta property="og:url" content="https://example.com/course">
<meta property="og:type" content="website">
```

**Twitter Card**

```html
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="HTML & SEO Master Class">
<meta name="twitter:description" content="Learn HTML and SEO from scratch">
<meta name="twitter:image" content="https://example.com/thumbnail.jpg">
```

---

### 2.5 Header Tags (H1-H6) SEO Strategy

Header tags create hierarchy and help SEO:

```html
<!-- ✅ CORRECT STRUCTURE -->
<article>
    <h1>Complete Guide to HTML</h1>
    <!-- Only ONE H1 per page -->
    
    <h2>Introduction to HTML</h2>
    <p>HTML is the foundation of all web pages...</p>
    
    <h2>HTML Basics</h2>
    <h3>Understanding Tags</h3>
    <p>Tags are the building blocks of HTML...</p>
    
    <h3>Understanding Attributes</h3>
    <p>Attributes provide additional information...</p>
    
    <h2>Advanced HTML</h2>
    <h3>Semantic HTML</h3>
    <p>Semantic HTML gives meaning to content...</p>
</article>

<!-- ❌ WRONG STRUCTURE (Don't do this) -->
<!-- <h1>Title</h1>
<h3>Skip H2</h3> -->
<!-- Jump in hierarchy is bad for SEO -->
```

**Header Tag Rules:**
1. Use only ONE `<h1>` per page
2. Use headers in order (H1 > H2 > H3 > H4...)
3. Don't skip levels
4. Include keywords naturally
5. Make headers descriptive

---

### 2.6 Image Optimization for SEO

**Proper Image Implementation**

```html
<!-- Image with all optimization attributes -->
<img 
    src="importance-of-seo.jpg"
    alt="Infographic showing the importance of SEO in digital marketing"
    title="Why SEO Matters"
    loading="lazy"
    width="800"
    height="600"
    srcset="
        importance-of-seo-small.jpg 480w,
        importance-of-seo-medium.jpg 768w,
        importance-of-seo-large.jpg 1200w"
    sizes="(max-width: 480px) 100vw, (max-width: 768px) 100vw, 100vw">
</img>

<!-- Responsive image with picture element -->
<picture>
    <source media="(max-width: 600px)" srcset="image-small.jpg">
    <source media="(max-width: 1000px)" srcset="image-medium.jpg">
    <img src="image-large.jpg" alt="Description">
</picture>
```

**Image SEO Best Practices:**
- Use descriptive alt text
- Compress images (reduce file size)
- Use appropriate formats (JPG for photos, PNG for graphics, WebP for modern browsers)
- Use responsive images with srcset
- Add width and height to prevent layout shift
- Use lazy loading for images below the fold
- Include images in sitemap

---

### 2.7 Schema Markup (Structured Data)

Schema markup helps search engines understand content. Use JSON-LD format:

```html
<!-- Article Schema -->
<script type="application/ld+json">
{
    "@context": "https://schema.org",
    "@type": "Article",
    "headline": "HTML & SEO Complete Guide",
    "description": "Learn HTML and SEO from beginner to advanced level",
    "image": "https://example.com/article-image.jpg",
    "author": {
        "@type": "Person",
        "name": "Ali Khan"
    },
    "datePublished": "2024-01-15",
    "dateModified": "2024-01-20"
}
</script>

<!-- Organization Schema -->
<script type="application/ld+json">
{
    "@context": "https://schema.org",
    "@type": "Organization",
    "name": "Web Academy",
    "url": "https://webacademy.com",
    "logo": "https://webacademy.com/logo.png",
    "contact": {
        "@type": "ContactPoint",
        "contactType": "Customer Service",
        "telephone": "+92-300-1234567"
    }
}
</script>

<!-- Product Schema -->
<script type="application/ld+json">
{
    "@context": "https://schema.org",
    "@type": "Product",
    "name": "HTML Course",
    "description": "Complete HTML and SEO course",
    "price": "4999",
    "priceCurrency": "PKR",
    "rating": {
        "@type": "AggregateRating",
        "ratingValue": "4.8",
        "reviewCount": "150"
    }
}
</script>
```

**Benefits of Schema Markup:**
- Rich snippets in search results
- Better click-through rates
- Improved SEO rankings
- Better voice search support

---

## DAY 3: BEST PRACTICES & ACCESSIBILITY

### 3.1 Mobile Responsiveness

**Viewport Meta Tag (Essential)**

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

This tells mobile browsers to:
- Use device width as viewport width
- Set initial zoom level to 1:1 (no zoom)

**Responsive Images**

```html
<!-- Flexible images that scale -->
<img src="image.jpg" alt="Description" style="max-width: 100%; height: auto;">

<!-- Mobile-first approach -->
<picture>
    <!-- Mobile (0-480px) -->
    <source media="(max-width: 480px)" srcset="image-mobile.jpg">
    <!-- Tablet (481-1024px) -->
    <source media="(max-width: 1024px)" srcset="image-tablet.jpg">
    <!-- Desktop (1025px+) -->
    <img src="image-desktop.jpg" alt="Responsive image">
</picture>
```

**Responsive Text and Layout**

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body { font-size: 16px; margin: 0; padding: 20px; }
        h1 { font-size: 2em; }
        
        /* Mobile first */
        .container { width: 100%; }
        
        /* Tablet */
        @media (min-width: 768px) {
            .container { width: 90%; margin: 0 auto; }
            h1 { font-size: 2.5em; }
        }
        
        /* Desktop */
        @media (min-width: 1200px) {
            .container { width: 1000px; }
            h1 { font-size: 3em; }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Responsive Website</h1>
        <p>Adapts to all screen sizes</p>
    </div>
</body>
</html>
```

---

### 3.2 Accessibility (A11Y)

Accessibility ensures everyone can use your website, including people with disabilities.

**Semantic HTML for Accessibility**

```html
<!-- ✅ GOOD - Semantic HTML -->
<header>
    <h1>Website Title</h1>
    <nav>
        <a href="/">Home</a>
        <a href="/about">About</a>
    </nav>
</header>

<main>
    <article>
        <h2>Article Title</h2>
        <p>Article content...</p>
    </article>
</main>

<footer>
    <p>&copy; 2024</p>
</footer>

<!-- ❌ BAD - Non-semantic HTML -->
<!-- <div class="header">
    <div class="title">Website Title</div>
    <div class="nav">
        <div class="link">Home</div>
    </div>
</div> -->
```

**ARIA (Accessible Rich Internet Applications)**

```html
<!-- Button with ARIA label -->
<button aria-label="Close menu" onclick="closeMenu()">✕</button>

<!-- Image with alt text (most important) -->
<img src="chart.png" alt="Sales chart showing 25% growth in Q1">

<!-- Skip to main content link -->
<a href="#main-content" class="skip-link">Skip to main content</a>
<main id="main-content">
    <!-- Main content -->
</main>

<!-- Form with labels -->
<label for="email">Email Address:</label>
<input type="email" id="email" name="email" aria-describedby="email-help">
<p id="email-help">We'll never share your email</p>

<!-- ARIA live regions for dynamic content -->
<div aria-live="polite" aria-atomic="true" id="notifications"></div>
<script>
    document.getElementById('notifications').textContent = 'Item added to cart!';
</script>

<!-- Navigation with ARIA current page -->
<nav>
    <a href="/" aria-current="page">Home</a>
    <a href="/about">About</a>
    <a href="/contact">Contact</a>
</nav>
```

**Color Contrast**

```html
<!-- Good contrast (WCAG AA) -->
<p style="color: #000; background: #fff;">Easy to read text</p>

<!-- Poor contrast (fails accessibility) -->
<!-- <p style="color: #ccc; background: #fff;">Hard to read text</p> -->

<!-- Check contrast ratio: https://webaim.org/resources/contrastchecker/
<!-- 4.5:1 for normal text (AA standard)
<!-- 7:1 for AAA standard
```

**Keyboard Navigation**

```html
<!-- Using semantic HTML helps keyboard navigation -->
<button>Clickable Button</button>
<a href="/page">Clickable Link</a>
<input type="text" placeholder="Focusable input">

<!-- Tab order (use sparingly) -->
<input type="text" tabindex="1">
<input type="text" tabindex="2">
<input type="text" tabindex="3">

<!-- Skip navigation with negative tabindex -->
<a href="#main" tabindex="-1">Skip to main</a>
```

---

### 3.3 Common SEO Mistakes to Avoid

**Mistake 1: Multiple H1 Tags**
```html
<!-- ❌ WRONG -->
<h1>Title 1</h1>
<h1>Title 2</h1>

<!-- ✅ CORRECT -->
<h1>Main Title</h1>
<h2>Subtitle</h2>
```

**Mistake 2: Missing Meta Descriptions**
```html
<!-- ❌ WRONG -->
<title>Page</title>

<!-- ✅ CORRECT -->
<title>Complete HTML Tutorial | Learn Web Development</title>
<meta name="description" content="Learn HTML from beginner to advanced with examples and best practices for SEO optimization.">
```

**Mistake 3: Poor Alt Text**
```html
<!-- ❌ WRONG -->
<img src="photo.jpg" alt="image">
<img src="photo.jpg" alt="photo of a person">

<!-- ✅ CORRECT -->
<img src="photo.jpg" alt="Ali Khan teaching HTML to students in classroom">
```

**Mistake 4: Broken Links**
```html
<!-- ❌ WRONG -->
<a href="/about-us-page">About</a> <!-- If page is /about -->

<!-- ✅ CORRECT -->
<a href="/about">About</a>
```

**Mistake 5: No Responsive Design**
```html
<!-- ❌ WRONG -->
<meta charset="UTF-8">
<!-- Missing viewport meta tag -->

<!-- ✅ CORRECT -->
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

**Mistake 6: Unoptimized Images**
```html
<!-- ❌ WRONG -->
<img src="3mb-photo.jpg" alt="Photo">

<!-- ✅ CORRECT -->
<img 
    src="photo-optimized.jpg" 
    alt="Detailed description"
    loading="lazy"
    width="800"
    height="600">
```

**Mistake 7: Not Using Semantic HTML**
```html
<!-- ❌ WRONG -->
<div class="header">
    <div class="nav">Menu</div>
</div>
<div class="content">Article</div>

<!-- ✅ CORRECT -->
<header>
    <nav>Menu</nav>
</header>
<main>
    <article>Article</article>
</main>
```

---

### 3.4 Complete Accessible & SEO-Optimized Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    
    <!-- SEO Meta Tags -->
    <title>Learn HTML & SEO - Complete Beginner's Guide 2024</title>
    <meta name="description" content="Comprehensive HTML and SEO course. Learn semantic HTML, forms, meta tags, schema markup, and best practices for ranking higher in Google.">
    <meta name="keywords" content="HTML, SEO, Web Development, Tutorial">
    <meta name="author" content="Web Academy Pakistan">
    <link rel="canonical" href="https://webacademy.com/html-seo-course">
    
    <!-- Open Graph for Social Media -->
    <meta property="og:title" content="Learn HTML & SEO - Complete Guide">
    <meta property="og:description" content="Master HTML and SEO optimization">
    <meta property="og:image" content="https://webacademy.com/course-thumbnail.jpg">
    <meta property="og:url" content="https://webacademy.com/html-seo-course">
    
    <!-- Schema Markup -->
    <script type="application/ld+json">
    {
        "@context": "https://schema.org",
        "@type": "Course",
        "name": "HTML & SEO Master Class",
        "description": "Learn HTML and SEO from beginner to advanced",
        "instructor": {
            "@type": "Person",
            "name": "Web Academy Team"
        },
        "price": "4999",
        "priceCurrency": "PKR"
    }
    </script>
</head>
<body>
    <!-- Skip to main content for accessibility -->
    <a href="#main-content" class="skip-link">Skip to main content</a>
    
    <!-- Header -->
    <header role="banner">
        <nav role="navigation" aria-label="Main navigation">
            <a href="/" aria-current="page">Home</a>
            <a href="/courses">Courses</a>
            <a href="/about">About</a>
            <a href="/contact">Contact</a>
        </nav>
    </header>
    
    <!-- Main Content -->
    <main id="main-content" role="main">
        <article>
            <h1>HTML & SEO Master Class</h1>
            
            <section>
                <h2>What You'll Learn</h2>
                <ul>
                    <li>HTML5 semantic elements</li>
                    <li>SEO optimization techniques</li>
                    <li>Accessibility best practices</li>
                    <li>Mobile responsiveness</li>
                </ul>
            </section>
            
            <section>
                <h2>Course Curriculum</h2>
                <ol>
                    <li>HTML Basics</li>
                    <li>HTML5 Features</li>
                    <li>SEO Fundamentals</li>
                </ol>
            </section>
        </article>
    </main>
    
    <!-- Aside -->
    <aside role="complementary" aria-label="Course sidebar">
        <h3>Quick Facts</h3>
        <ul>
            <li>Duration: 3 days</li>
            <li>Level: Beginner to Intermediate</li>
            <li>Price: Rs. 4,999</li>
        </ul>
    </aside>
    
    <!-- Footer -->
    <footer role="contentinfo">
        <p>&copy; 2024 Web Academy. All rights reserved.</p>
    </footer>
</body>
</html>
```

---

## Practice Checklist

**After Day 1, students should:**
- [ ] Create a well-structured HTML page with semantic elements
- [ ] Build at least one form with various input types
- [ ] Create organized data table
- [ ] Use proper heading hierarchy

**After Day 2, students should:**
- [ ] Optimize all images with alt text and responsive sizing
- [ ] Add meta tags (title, description, viewport)
- [ ] Embed audio/video content
- [ ] Add schema markup to a page

**After Day 3, students should:**
- [ ] Create a fully responsive website (mobile & desktop)
- [ ] Ensure WCAG AA accessibility compliance
- [ ] Fix all SEO issues
- [ ] Pass accessibility audit tool (WAVE, Lighthouse)

---

## Resources for Students

**Free SEO Tools:**
- Google Search Console (check indexing)
- Lighthouse (test performance & SEO)
- WAVE (accessibility checker)
- Schema.org (schema markup generator)
- WebAIM (contrast