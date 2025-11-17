# Github User Created Demo

A single-page web application that fetches Github user data via the Github API and displays the account creation date in YYYY-MM-DD UTC format.

## Setup

1. Open the `index.html` file in a web browser to run the application.

## Usage

1. Enter a Github username in the input field.
2. Click the "Get Created At" button to fetch the user's creation date.
3. The creation date will be displayed below the form in YYYY-MM-DD UTC format.

## Explanation

This application uses the Github API to fetch user data and extract the creation date. The `index.html` file contains the HTML, CSS, and JavaScript code for the application. The JavaScript code uses the `fetch` API to send a GET request to the Github API and retrieve the user data. The creation date is then extracted from the user data and displayed on the page.

## Features

* Fetches Github user data via the Github API
* Displays the account creation date in YYYY-MM-DD UTC format
* Handles errors and loading states
* Uses Bootstrap 5 for styling
* Responsive design