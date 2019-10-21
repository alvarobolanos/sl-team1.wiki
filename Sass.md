# What is it and why should I get it?

> Sass is the most mature, stable, and powerful professional grade CSS extension language in the world.

In other words, Sass is a program that runs behind the sceens watching your Sass code and converts it into CSS automatically.

> It allows you to use variables, nested rules, mixins, functions, and more, all with a fully CSS-compatible syntax.

What's more, it keeps your CSS code organized and simply works better in coder's minds. It's the way that CSS should've been designed to work.

Here's a [quick peek at what Sass can do.](https://sass-lang.com/guide))

# Getting Sassy

Here's the official guide on [how to install Sass in your operating system](https://sass-lang.com/install).

> Pro tip: Even while running as administrator/sudo, I had some issues where the installer couldn't create a file. I remember having created it for it before re-running the installation. Make sure to look at what the terminal/power shell is telling you as the error logs are useful.

# Get me started

Here's a quick [Saass Reference Guide](https://sass-lang.com/guide)

Here's how I get Sass to watch my .sass file and turn it into .css:

1. Open your terminal or power shell. 
    > Pro Tip: I prefer opening my terminal within Visual Studio Code using the shortcut (Control + ~). The Squigly line is just above the Tab ⇥.

1. Navigate to where you've cloned the repository:
    In my case here's my path: `/Users/alvaro/Desktop/sl-team1/static/stylesheets`
    [[/images/sass_watch.png]]
    This is where you will create your .sass file and the Sass program will convert it into a .css file.

1. Here's the format of the command you need to make magic with Sass:

    `sass --watch input.sass output.css`
    
    The `--watch` flag will keep the program running and looking for changes in your `input.sass` to generate your `output.css`.
    [[images/sass_running.png]]
    Sass normally outputs any warnings or suggestions to erros that you may have that prevent it from compiling your css. If you know what you are doing and would like Sass to be quiet you may use the -q.
    [[images/sass_other.png]]  

Here's a look at the input and output, in our case the style.sass and the style.css:

[[images/sass_tocss.png]]

Great. Now we're cooking!

# From CSS to Sass

Here's a way to [turn those css files into Sass](https://css2sass.herokuapp.com/). We shouldn't need it unless you work on the css directly but I advise against it. **Please reach out to Alvaro if you really need to modify the CSS, I'm sure that we can accommodate your request by using Sass to keep the CSS organized.**