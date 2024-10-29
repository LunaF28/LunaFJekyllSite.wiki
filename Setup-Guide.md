# Setup Guide

This document outlines how to set up [my portfolio](https://lunaf28.github.io/LunaFJekyllSite/), built with the Freelancer theme from [Start Bootstrap](https://startbootstrap.com/). The theme is configured to create a clean, one-page portfolio layout that uses posts to show the work rather than separate pages, optimized for freelancers and professionals.

## Some Background and how to Set Up

### 1. Responsive Layout
The site leverages the Bootstrap framework to provide a fully responsive design that adjusts to different screen sizes, ensuring optimal viewing on mobile, tablet, and desktop devices.

### 2. Customizable Sections
The layout includes several modular sections, such as:

- **About**: Brief introduction and personal details.
- **Portfolio**: Image-based gallery to showcase projects or work samples.
- **Contact**: Contact form and social media links for easy connectivity.

These sections are fully customizable within the `_config.yml` and `.md` files, but I would not recommend changing them if you want to run *my* website. If you want to run your own, see [the freelancer template](https://startbootstrap.com/theme/freelancer).

### 3. Jekyll Plugins and Gems

The Gemfile incorporates various plugins to enhance functionality:

- **Jekyll**: The main static site generator, set to version `4.3`, ensuring compatibility with the latest features and security updates.
- **Rouge**: Syntax highlighter used to format and color-code code blocks within the site.
- **HTML-Proofer**: A validation tool that checks HTML, links, images, and more to ensure there are no broken elements.
- **kramdown-parser-gfm**: Provides support for GitHub Flavored Markdown (GFM), allowing for extended Markdown features.
- **jekyll-watch**: Facilitates live updates by monitoring file changes and auto-reloading the server.
- **webrick**: Used as a lightweight server for local development and testing.

### 4. Dependency Management with Bundler and Running The Site

Bundler is used to manage the dependencies specified in the `Gemfile`, ensuring all necessary gems are installed and compatible. The following commands can be used for setting up and maintaining the environment:

To install this Jekyll site locally, follow these steps:

#### Install Jekyll
`gem install jekyll bundler`

#### Clone the repository
`git clone https://github.com/yourusername/your-repo.git`

#### Navigate into the directory
`cd your-repo`

#### Build and serve the site locally
`bundle exec jekyll serve`

### 5. Issues
If you are having any issues with setup, contact me at [fothergill.luna@gmail.com](fothergill.luna@gmail.com)!