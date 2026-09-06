= 📝 Examples =

== Basic Page ==
{{{
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Site</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/glowdown-js/ultra-css/ultra.css">
</head>
<body>
    <header>
        <h1>My Website</h1>
        <p>Built with Ultra CSS</p>
        <nav>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>
    
    <main>
        <section>
            <h2>Welcome</h2>
            <p>This is a complete page using Ultra CSS.</p>
            <button data-variant="primary">Learn More</button>
        </section>
    </main>
    
    <footer>
        <p>© 2025 My Site</p>
    </footer>
</body>
</html>
}}}

== Page with Theme Toggle ==
{{{
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Theme Demo</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/glowdown-js/ultra-css/ultra.css">
</head>
<body>
    <div class="theme-toggle-area">
        <span>🌓 Theme</span>
        <button onclick="document.documentElement.setAttribute('data-theme','light')">☀️ Light</button>
        <button onclick="document.documentElement.setAttribute('data-theme','dark')">🌙 Dark</button>
        <button onclick="document.documentElement.removeAttribute('data-theme')">↺ Reset</button>
    </div>
    
    <header>
        <h1>Theme Demo</h1>
        <p>Click the buttons above to switch themes.</p>
    </header>
    
    <section>
        <h2>Content</h2>
        <p>This page demonstrates dark/light mode switching.</p>
        <button data-variant="primary">Click Me</button>
    </section>
</body>
</html>
}}}

== Full Featured Page ==
See the [[Showcase]] page for a complete example.

== Utility Classes ==

=== Flexbox ===
{{{
<div class="flex-row">Horizontal flex</div>
<div class="flex-col">Vertical flex</div>
<div class="flex-center">Centered flex</div>
}}}

=== Spacing ===
{{{
<div class="mt-sm">Margin top small</div>
<div class="mb-lg">Margin bottom large</div>
<div class="gap-md">Gap medium</div>
}}}

=== Text Alignment ===
{{{
<p class="text-center">Centered text</p>
<p class="text-right">Right aligned</p>
}}}

=== Hide Elements ===
{{{
<div class="hidden">Hidden element</div>
<span class="sr-only">Screen reader only</span>
}}}