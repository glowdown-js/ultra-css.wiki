= 🎨 Components =

All components use glassmorphism and smooth transitions.

== Buttons ==

=== Basic Variants ===
{{{
<button>Default</button>
<button data-variant="primary">Primary</button>
<button data-variant="outline">Outline</button>
<button data-variant="success">Success</button>
<button data-variant="danger">Danger</button>
}}}

=== Size Variants ===
{{{
<button data-size="sm">Small</button>
<button data-size="lg">Large</button>
}}}

=== Disabled State ===
{{{
<button disabled>Disabled</button>
}}}

== Forms ==

=== Text Inputs ===
{{{
<label for="name">Name</label>
<input type="text" id="name" placeholder="Your name">

<label for="email">Email</label>
<input type="email" id="email" placeholder="you@example.com">

<label for="password">Password</label>
<input type="password" id="password" placeholder="Enter password">
}}}

=== Textarea ===
{{{
<label for="message">Message</label>
<textarea id="message" rows="4" placeholder="Write your message..."></textarea>
}}}

=== Select ===
{{{
<label for="country">Country</label>
<select id="country">
    <option value="">Select...</option>
    <option value="us">United States</option>
    <option value="uk">United Kingdom</option>
</select>
}}}

=== Checkbox & Radio ===
{{{
<input type="checkbox" id="agree">
<label for="agree" style="display:inline">I agree</label>

<input type="radio" id="option1" name="options" checked>
<label for="option1" style="display:inline">Option 1</label>
<input type="radio" id="option2" name="options">
<label for="option2" style="display:inline">Option 2</label>
}}}

=== Range ===
{{{
<label for="range">Range</label>
<input type="range" id="range" min="0" max="10" value="5">
<output>5</output>
}}}

=== File ===
{{{
<label for="file">Upload File</label>
<input type="file" id="file">
}}}

=== Progress & Meter ===
{{{
<progress value="75" max="100">75%</progress>
<meter value="0.8">80%</meter>
}}}

=== Submit & Reset ===
{{{
<input type="submit" value="Submit">
<input type="reset" value="Reset">
}}}

== Tables ==
{{{
<table>
    <caption>Table Caption</caption>
    <thead>
        <tr>
            <th>Header 1</th>
            <th>Header 2</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Data 1</td>
            <td>Data 2</td>
        </tr>
    </tbody>
</table>
}}}

== Details / Summary ==
{{{
<details>
    <summary>Click to expand</summary>
    <p>Hidden content here.</p>
</details>
}}}

== Blockquotes ==
{{{
<blockquote>
    "Quote text here."
    <cite>Author Name</cite>
</blockquote>
}}}

== Code Blocks ==
{{{
<pre><code>function hello() {
    console.log("Hello World!");
}</code></pre>
}}}

== Figures ==
{{{
<figure>
    <img src="image.jpg" alt="Description">
    <figcaption>Figure caption</figcaption>
</figure>
}}}