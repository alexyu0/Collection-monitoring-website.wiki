Welcome to the Collection-monitoring-website wiki!

The website is built with HTML/CSS and JavaScript (d3.js and jQuery) on the front end and Flask and mod_wsgi on Apache. PostgreSQL is used for getting database results from previous crawls.

## Changing layout and styling
* HTML files are stored in /var/www/wsgi/templates/ and CSS files are stored in /var/www/html/assets/css/. 
* The name of the main Flask file being read in collector.wsgi may need to be renamed for changes in HTML files to be registered (more on Flask and wsgi files later). Each HTML file links to the main.css file, and the css file with the same name 

## Changing graphs and tables
* Data for graphs and tables are received from server witH JS AJAX requests, then displayed using d3.js. 
* JS files stored in /var/www/html/assets/js/
* Each HTML file links to a JS file with the same name, which mostly handles AJAX requests needed for each page and small animations, and also links to helper.js, as well as jQuery files
* helper.js handles displaying the data in graphs and tables so modify this file to change layout of graphs and tables
* If you want to change the data displayed, change response from server, how it's parsed, and how the data is passed to functions in helper.js

## View functions
* Main Flask file is in /var/www/wsgi and is named routes.py
* There is a view function that just calls render_template() for each HTML page so if you want to add new page, need to include a new view function and call render_template on that new HTML file
* There is a view function and route for each AJAX request, where path specified in app.route is the path used for AJAX request. Change how/what data is gathered from PostgreSQL database and/or how the data is formatted for response here 

## WSGI
* mod_wsgi is used to make sure AJAX requests to code doesn't just return as plain text, and because Python friendly
* wsgi file is in /var/www/wsgi and is named collector.wsgi
* In the from ... import app statement, make sure name in ... to match name of main Flask file
* Last 2 lines makes sure errors are logged in /var/log/apache2/error.log