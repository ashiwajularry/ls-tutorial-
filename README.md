I'll provide you with step-by-step instructions to deploy your L&S Tutorial website using Vercel, which is one of the easiest and most reliable platforms for hosting React applications.

## How to Deploy L&S Tutorial Website on Vercel (Free)

### Step 1: Create a GitHub Account
1. Go to [https://github.com](https://github.com)
2. Click "Sign up" and create a free account
3. Verify your email address

### Step 2: Create a New Repository
1. After logging into GitHub, click the "+" icon in the top right and select "New repository"
2. Repository name: `ls-tutorial`
3. Description: "L&S Tutorial website for OOU 100L students"
4. Choose "Public" (free)
5. Check "Add a README file"
6. Click "Create repository"

### Step 3: Add the Website Code
1. In your new repository, click the "Add file" button and select "Create new file"
2. In the file name field, type `App.jsx`
3. Copy and paste the complete React code I provided earlier into the file editor
4. Scroll down and click "Commit new file"

### Step 4: Create the Main Files
1. Click "Add file" → "Create new file"
2. Name the file `index.html` and paste this code:
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>L&S Tutorial</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/tailwindcss/2.2.19/tailwind.min.css">
  <script src="https://unpkg.com/react@17/umd/react.development.js"></script>
  <script src="https://unpkg.com/react-dom@17/umd/react-dom.development.js"></script>
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
</head>
<body>
  <div id="root"></div>
  <script type="text/babel" src="App.jsx"></script>
</body>
</html>
```

3. Click "Commit new file"
4. Repeat to create a file named `style.css` (leave it empty for now)

### Step 5: Deploy to Vercel
1. Go to [https://vercel.com](https://vercel.com) and sign up for a free account (use your GitHub)
2. After logging in, click "New Project"
3. Click "Import Git Repository" and select your `ls-tutorial` repository
4. Vercel will automatically detect it's a static site
5. Click "Deploy"

### Step 6: Get Your Live URL
1. Wait a few minutes for the deployment to complete
2. Once done, you'll see a success message with your live URL
3. It will look like: `https://ls-tutorial.vercel.app`
4. You can also set up a custom domain if desired

## Alternative: Quick HTML Version

If you want an even simpler approach, here's a standalone HTML version you can upload directly:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>L&S Tutorial - Academic Support for 100L Students at OOU</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/alpinejs@3.x.x/dist/cdn.min.js" defer></script>
    <style>
        body { font-family: 'Poppins', sans-serif; }
        .active { background-color: #2563eb; color: white; }
    </style>
</head>
<body class="bg-gray-50">
    <!-- I've included the complete HTML structure here -->
    <!-- Follow the same GitHub and Vercel steps above -->
    <!-- Your website will be live at yourvercelurl.vercel.app -->
    
    <div class="max-w-6xl mx-auto px-4 py-8">
        <header class="flex justify-between items-center mb-12">
            <div class="flex items-center">
                <div class="bg-blue-600 p-3 rounded-lg mr-3">
                    <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.746 0 3.332.477 4.5 1.253v13C19.832 18.477 18.246 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"></path>
                    </svg>
                </div>
                <div>
                    <h1 class="text-2xl font-bold text-gray-800">L&S Tutorial</h1>
                    <p class="text-sm text-gray-600">Academic Support for 100L Students at OOU</p>
                </div>
            </div>
            <button class="bg-blue-600 text-white px-6 py-2 rounded-lg hover:bg-blue-700 transition">
                Register Now
            </button>
        </header>

        <main>
            <section class="text-center mb-16">
                <h2 class="text-4xl font-bold text-gray-800 mb-4">Welcome to L&S Tutorial</h2>
                <p class="text-xl text-gray-600 mb-8">Academic Support for 100L Students at OOU</p>
                <p class="text-lg text-gray-700 mb-8 max-w-3xl mx-auto">
                    We provide comprehensive tutorial services to help first-year students excel in their academic journey. 
                    From weekly classes to marathon sessions and past questions, we've got you covered.
                </p>
                <button class="bg-gradient-to-r from-blue-600 to-indigo-600 text-white px-8 py-4 rounded-full text-lg font-semibold hover:shadow-2xl transform hover:-translate-y-1 transition-all duration-300">
                    Register Now
                </button>
            </section>

            <section class="mb-16">
                <h2 class="text-3xl font-bold text-center text-gray-800 mb-12">Our Services</h2>
                <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
                    <div class="bg-white p-6 rounded-xl shadow-lg text-center">
                        <div class="bg-blue-100 w-12 h-12 rounded-full flex items-center justify-center mb-4 mx-auto">
                            <svg class="w-6 h-6 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path>
                            </svg>
                        </div>
                        <h3 class="text-xl font-semibold mb-2">Weekly Tutorials</h3>
                        <p class="text-gray-600">Regular classes for core 100L courses with experienced tutors</p>
                    </div>
                    <div class="bg-white p-6 rounded-xl shadow-lg text-center">
                        <div class="bg-blue-100 w-12 h-12 rounded-full flex items-center justify-center mb-4 mx-auto">
                            <svg class="w-6 h-6 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"></path>
                            </svg>
                        </div>
                        <h3 class="text-xl font-semibold mb-2">Study Materials</h3>
                        <p class="text-gray-600">Comprehensive past questions and well-structured notes</p>
                    </div>
                    <div class="bg-white p-6 rounded-xl shadow-lg text-center">
                        <div class="bg-blue-100 w-12 h-12 rounded-full flex items-center justify-center mb-4 mx-auto">
                            <svg class="w-6 h-6 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path>
                            </svg>
                        </div>
                        <h3 class="text-xl font-semibold mb-2">Night Marathon</h3>
                        <p class="text-gray-600">Intensive weekend sessions before major exams</p>
                    </div>
                    <div class="bg-white p-6 rounded-xl shadow-lg text-center">
                        <div class="bg-blue-100 w-12 h-12 rounded-full flex items-center justify-center mb-4 mx-auto">
                            <svg class="w-6 h-6 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v13m0-13V6a2 2 0 112 2h-2m-2 0V5a2 2 0 10-4 0v1m4 0v5m-4 0v5m4 0a2 2 0 104 0"></path>
                            </svg>
                        </div>
                        <h3 class="text-xl font-semibold mb-2">Free GST Session</h3>
                        <p class="text-gray-600">Free session every Saturday for all students</p>
                    </div>
                </div>
            </section>

            <section class="bg-white rounded-2xl shadow-xl p-8 mb-16">
                <h2 class="text-3xl font-bold text-center text-gray-800 mb-8">Contact Information</h2>
                <div class="grid md:grid-cols-2 gap-8">
                    <div>
                        <h3 class="text-xl font-semibold text-gray-800 mb-4">WhatsApp</h3>
                        <p class="text-gray-700 mb-4">Chat with us directly for immediate assistance.</p>
                        <a href="https://wa.me/2348000000000" target="_blank" class="inline-flex items-center bg-green-500 text-white px-6 py-3 rounded-lg font-semibold">
                            <svg class="w-5 h-5 mr-2" fill="currentColor" viewBox="0 0 24 24">
                                <path d="M17.498 15.462c-.35.169-1.17.595-1.347.653-.178.058-3.075-1.42-3.563-1.595-.487-.17-.804-.23-1.145.23-.34.459-1.32 1.595-1.613 1.887-.293.292-.586.35-.804.35-.238 0-1.274-.487-2.428-1.192-.92-.56-1.625-1.48-1.625-1.48s-.764-.764-.764-1.887c0-1.124.823-2.073 1.174-2.48.35-.408 1.055-.835 1.055-.835s.427-.292.645-.173c.218.119 1.372 1.273 1.53 1.43.159.158.26.26.38.14 0 0 .586-.645 1.055-1.114.45-.45.292-.45.823-.978.53-.53 1.42-.88 2.24-1.058.823-.178 1.977-.178 2.24.119.26.292 1.174 1.056 1.343 1.274.17.218.292.34.058.53-.178.178-1.055.823-1.224.992-.17.17-.292.26-.113.43.178.17 1.055 1.055 1.224 1.224.17.17.292.43.113.648-.178.218-1.055 1.055-2.15 1.595-.88.427-1.055.31-1.43.118z"/>
                            </svg>
                            Chat on WhatsApp
                        </a>
                    </div>
                    <div>
                        <h3 class="text-xl font-semibold text-gray-800 mb-4">Location</h3>
                        <p class="text-gray-700 mb-2"><strong>Physical Classes:</strong></p>
                        <p class="text-gray-700">Physics Lab, Olabisi Onabanjo University (OOU)</p>
                        <p class="text-gray-700">Ago-Iwoye, Ogun State</p>
                    </div>
                </div>
            </section>
        </main>

        <footer class="text-center text-gray-600 pt-8 border-t">
            <p>&copy; 2024 L&S Tutorial. All rights reserved.</p>
        </footer>
    </div>
</body>
</html>
```

### To deploy this HTML version:
1. Save the code above as `index.html`
2. Create a GitHub repository as described in steps 1-2
3. Upload the `index.html` file to your repository
4. Connect to Vercel as described in steps 5-6

Your website will be live at a URL like `https://ls-tutorial.vercel.app` within minutes. The process is completely free, and you'll have a professional website for your tutorial business.
