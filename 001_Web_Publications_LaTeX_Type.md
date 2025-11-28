# ${I}$ Heading
## Primary Section Headings `<h2>`
### Secondary Lower Level Headings `<h3>`
#### Not Recommended for Use `<h4> - <h6>`

---
# $II$ Paragraph <p>
Markdown interpretes a sequence of text lines, separated from others by a blank line, as a paragraph and translates it into an HTML `<p>` element.  

This is the first paragraph have <mark>a blank line</mark> in the front and have <mark> a backflash</mark> at the end.\
This is the second paragraph use <mark>two spaces</mark> at the end of line.  
This is the third paragraph use <mark>a blackflash</mark> at the end of line.

---
# $III$ Images <p>
![](./img/right_triangle_001.png)

---
<figure>
  <img src="./img/right_triangle_001.png">
  <figcaption>Fig 1: The right triangle</figcaption>
</figure>

---
# $IV$ Blockquote <p>
> A human being is part of a whole called us <q>Universe<q>.
> &mdash; Albert Einstein, *A Man of Many Parts*

<p>My favorite Miss Manners quotes:</p>
<blockquote>
    <p>Allowing an unimportant mistake to pass without comment is a wonderful social grace.</p>
    <p>Ideological differences are no excuse for rudeness.</p>
</blockquote>

---
# $V$ List and Nested List
* List:
<ol>
    <li>one</li>
    <li>two</li>
</ol>

- tree
- four

<ul>
    <li>five</li>
    <li>six</li>
</ul>

* Nested List:
<ul>
    <li>Fruit
        <ul>
            <li>Apple</li>
            <li>Orange</li>
            <li>Banana</li>
        </ul>
    </li>
    <li>Dairy
        <ul>
            <li>Milk</li>
            <li>Cheese</li>
        </ul>
    </li>
</ul>  

* Fruit
  * Apple
    * Orange
          * Bananag

+ Dairy
1. Milk
   1. Cheese
      1. Cake

---
# $VI$ Inline Markdown
<figure>
    <img src="./img/Inline_Markdown_Markup.png">
    <figcaption>Table 2: Some Inline Markdown / Markup</figcaption>
</figure>

---
# $VII$ Table <p>
<figcaption> Table 3: Column alignment </figcaption>

| Left | Center | Right |
|:-|:-:|-:|
|L|C|R| 

---
# $VIII$ Wrapping Text
<aside>

   ![aside image](./img/right_triangle_001.png "triangle aside")
   <figcaption> Fig. 6: Triangle aside</figcaption>

</aside>

* Wrapping Text around figures, listing, <small>etc</small>.

* This is not a Markdown feature. Also text wrapping is controversial discussed regarding its use in scientific papers. <br>But if you want that, HTML `<aside>` comes for help. HTML specification recommends to use `<aside>` only for content that is indirectly related to the main article content.

* <mark> Note the general fact, that we can use Markdown text inside of HTML block elements, as long as it starts and ends with a blank line. </mark>

---
# $IX$ Math Support
* inline Math :
$$
f(x) = \int_{-\infty}^{\infty}\hat 
        f(\xi)e^{2 \pi i \xi x} 
        \, d\xi
$$
* display math expressions :
$$e^{ix} = \cos x + i\sin x$$
* commutative diagrams :
$$\begin{CD} A @>a>> B \\ @VbVV @AAcA \\ C @= D \end{CD}$$

---
# $X$ Document Structure
* <mark> Note that Frontmatter syntax used here must strictly obey JSON syntax. So it is more restrictive than YAML based Frontmatter syntaxes. </mark>
<body>
  <header>
  <link rel="stylesheet" href="https://latex.vercel.app/style.css">
  </header>
  <main> ... </main>
</body>

---
# $XI$ Mermaid
<aside>

::: mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
:::

</aside>

```mermaid
architecture-beta
    service user(mdi:account)
    service lambda(logos:aws-lambda)

    user:R --> L:lambda
```
* mermaid examples:
```mermaid
graph LR
    fa:fa-check-->fa:fa-coffee
```
<br>

---
# $XII$ Code Blocks
* md_ver: inline `code`
```js
function print({x=0,y=0}) {
    return `(${x},${y}`;
};
console.log(print({x:3, y:4}));
```
<figcaption>Code 1: JavaScript function</figcaption><br>

* html_ver: <br> 
When <code>x = 3</code>, that means <code>x + 2 = 5</code>

<pre><code> Jeff 15
    Sam 11
        Robin 6
</code></pre>
<figcaption>Code 2: Other format</figcaption><br>

---
# $XIII$ Links
* md_ver:\
The first link at <https://xxx.com>\
The second link at [yyy](https://yyy.com)\
The third link at [Zzz][3] that has a lot of [zzZ][3] stacks.

[3]:https://zzz.com

* html_ver:<br>
The first link at <a href="https://xxx.com">https://xxx.com</a><br>
The second link at <a href="https://yyy.com">yyy</a><br>
The third link at <a href="https://zzz.com">Zzz</a> that has a lot of <a href="https://zzz.com">zzZ</a> stacks.