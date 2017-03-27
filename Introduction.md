# Introduction

The new SWE website is built with [Middleman](https://middlemanapp.com/). Middleman is a Ruby-based framework that serves as a static site generator. A *static site* is a website that is not dynamic and is strictly built off of HTML/CSS/Javascript. The SEASnet server that hosts our website does not support dynamic web pages that are used to build sites that rely on PHP (IE WordPress sites) and other languages. 

The main issue with building a static site from scratch is that a lot of code is repeated everywhere. Our old site had pages upon pages of HTML/CSS that was repeated without maintenance. With Middleman, we can create custom HTML/CSS but only define it one place. The section below gives a brief overview of how Middleman facilates this type of design. 

##  A Brief Overview of Middleman 

### HAML
An important aspect of reducing code is reducing the amount of code you have to write. Writing HTML is a pain. There are a lot of opening and closing brackets and it just takes forever to write. 

This is why we use [HAML](http://haml.info/), an abstraction of HTML that is cleaner and faster to type. 

It takes code that looks like this: 

```
<section class=”container”>
  <h1><%= post.title %></h1>
  <h2><%= post.subtitle %></h2>
  <div class=”content”>
    <%= post.content %>
  </div>
</section>
```

into this: 

```
%section.container
  %h1= post.title
  %h2= post.subtitle
  .content
    = post.content
```

A good analogy for HAML vs HTML is that HAML is typing "lol" while HTML is tying out the full sentence: "laugh out loud".

Middleman comes with a HAML interpreter that reads in the HAML code you write and builds our site with the actual HTML. So don't fret, if you peek into our source code on the site, you'll still see HTML. 

This is why our files extensions are a bit weird. Instead of `.html`, you'll see `.html.haml`. 

**IMPORTANT:** Middleman's also supports other templating languages like ERB. In fact, a lot of guides you'll see on the internet will be written in ERB instead. Don't fret, here's a handy [ERB/HTML to HAML Converter](http://htmltohaml.com/) to help you out.  

### Layouts and Partials
Middleman utilizes via **layouts** and **partials** to reduce repeated code. 

A **layout** is a HTML file that defines the "template" for every single page in our website. For example, our layout is defined in `source/layouts/layout.haml`. The layout defines the main header and the layout for where the main content will go (a simple column). The layout does not include the actual content. Instead it utilizes a `yield` tag that indicates that the content HTML will be injected here. You'll see the yield tag in `layout.haml`. In addition, the layout defines where our navigation bar and footer will go. 

However, the navigation and footer is not defined in `layout.haml`. Instead, they are defined in a **partial**. A partial defines a single element, such as a  navigation bar or our footer. Each partial gets its own HTML file. The idea behind partials is that you can define the HTML/CSS of specific elements so they can be easily maintained and placed wherever you need them to be. For example, our navigation partial is defined in `source/_nav.haml`. Partials must be named with the `_` prefixing the filename. 

By using both layouts and partials we reduce the amount of HTML present in each page. Besides our layout file and the partials, every other HTML file solely focuses on the unique content for that page. 

### Frontmatter

On the top of every content page you'll see the following: 

```
---
title: SWE Board 2016-2017
bgcolor: "#E57D3C"
bgimage: "/images/gear-overlay.png"
splashtext: "<br> SWE Board 2016-2017"
---
```

This is what Middleman calls [Frontmatter](https://middlemanapp.com/basics/frontmatter/). Frontmatter is data content associated with the page itself. Frontmatter can contain anything, so I utilized frontmatter to define what goes on the header for each page.  

### Data

Middleman also allows for us to define data in a separate folder. This makes our  lives easier as we don't have to hard code the website content into our code. However, this doesn't mean we can't. A good portion of the site's content is still hard coded because it's easier. For example, committee descriptions are hard coded in because that doesn't change as often. However, our announcements change every week so we utilize a data file to import our announcement information. 

Before I delve into how data files work, please review Middleman's guide on [Data Files](https://middlemanapp.com/advanced/data-files/). 

You can find all our data files in the `/data` folder. We define our data files as YAML files. The idea behind a YAML file is that every item defined is considered an object with specific keys and values. For example, in `/data/board.yaml`, a single board member object is defined as: 

```
-   name: Dummy Name
    image: "/images/exec/DummyName.JPG"
    position: Dummy
    year: Dummy Year
    major: Dummy    
    interests: Being dumb 
    loves: Dumb people 
    contact: mailto:dummy.swe.ucla@gmail.com
    contact_for: Dumy stuff
```

A board member has the following attributes associated with it: a name, an image, a position, year, ect. 

The attribute `name` is the **key** and `Dummy Name` is the **value**. The `board.yaml` file has several of these objects for each board member.

So how is this data used? Take a look at `/source/about/swe-board.html.haml`. 

The page is generated by looping through each board member object like so: 

```
- data.board.each do |e|
```

It then extracts the information it needs, such as using the position information to act as the header for each board member block: 

```
%h2 
	= e["position"]
```


