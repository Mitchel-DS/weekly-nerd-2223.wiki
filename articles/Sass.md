# Sass

## Introduction

One of the things I learned that I have been using since the beginning of this whole course is Sass, because it just makes CSS so much easier to use. I have been using it for every project I have done so far. During one of the weekly nerds our guestspeaker Chanel Mepschen mentioned that she uses Sass at work. This got me thinking about Sass and how it is used in the industry. So I decided to do some research about Sass.

## What is Sass?

Sass is what they call a "CSS pre-processor". It is an extension to CSS that adds features that are not currently available in CSS. Think about custom variables, code nesting, etc. This will make your coding much cleaner and easier to read. It also prevents you from having to repeat yourself over and over again. 

## Why use Sass?

Sass is a great tool even if you are just starting out with CSS. It is easy to learn and it will make your life a lot easier. It is also a great tool to use when working on a project with multiple people. You don't even have to use the way Sass is meant to be used. You can still use it as a normal CSS file and it will still compile just fine.

It works in every browser, because it will compile to normal CSS. So you don't have to worry about that.

### Examples

#### Variables

```scss
$font-stack:    Helvetica, sans-serif;
$primary-color: #333;

body {
  font: 100% $font-stack;
  color: $primary-color;
}
```

Although some people might prefer to use CSS variables, Sass variables are still a great way to make your code cleaner and easier to read.

#### Nesting

```scss
nav {
  ul {
	margin: 0;
	padding: 0;
	list-style: none;
  }

  li { display: inline-block; }

  a {
	display: block;
	padding: 6px 12px;
	text-decoration: none;
  }
}
```
Nesting was for me one of the biggest reasons to start using Sass. This way you avoid a lot of repetition and will make it a lot more readable and easier to understand. 

## Disadvantages?

There are not a lot of disadvantages to using Sass. The few that I could find didn't hold a lot of backbone. For example that you have to learn the new features, which is the case for everything. One thing that might turn into a problem, could be that you lose the ability to use your browsers build-in element inspector.

## Conclusion

Sass is an amazing tool that will make a lot of things easier for you. It offers a lot of functionalities that are simple missing in CSS. 

## Refrences
- [Sass](https://sass-lang.com/)
- [4 Reasons to Use Sass in Your Frontend Project](https://blog.bitsrc.io/4-reasons-to-use-sass-in-your-frontend-project-bce88631c602)
- [Sass Advantages and Disadvantages](https://www.javatpoint.com/sass-advantages-and-disadvantages)