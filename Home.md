Welcome to the uetl wiki!

uetl - upload CSV file, extract the data, transform it to make it SQL compatible and finally load it in PostgrSQL DB.

This is a simple utility developed with Node, Express and bunch of good NPM packages like PG to interact with PostgreSQL DB, convert-csv-to-json to convert CSV data into array of JSON objects, multer to upload the files, node-schedule to create cron job which runs after every 1 min. and picks up a file randomly (using select-random-file npm package) in the uploads directory and start processing it and finally insert it in the DB

On the client side it uses HTML, Bootstrap CSS, Jquery and Knockout.js to communicate with the Express server asynchronously.
